---
Feature Name: cancelable-timers
Start Date: 2025-08-02
RFC PR: "https://github.com/crystal-lang/rfcs/pull/14"
Implementation PR: "https://github.com/crystal-lang/crystal/pull/18022"
Issue: N/A
---

# Summary

I propose to introduce a cancelable timer, designed to be low level, yet simple
and efficient, allowing higher level abstractions, such as a pool of connections
for example, to easily add timeout features.


# Motivation

Synchronization primitives, such as mutexes, condition variables or pools, could
take advantage of a simple timeout mechanism. For example try to checkout a
connection from the pool and fail after 5 seconds.

Crystal already provides the `sleep` method that suspends the execution of a
fiber for some time and eventually resumes it. A sleep timer will necessarily
expire and cannot be canceled. We can technically resume the fiber early (just
enqueue it), but since we can't cancel the sleep timer the fiber would be
resumed twice: once manually, and a second time when the timer expires.

Crystal also implements a timeout action for `select`, which is great when we
have channels, but would require to create virtual channels when all we need is
the timeout feature.

Adding timeouts to all the synchronization primitives in the stdlib, and
possibly to custom ones in shards and applications, should ideally not be much
harder than calling `#sleep`.


# Terminology

- `event loop` enables non-blocking operations. See [RFC 0007] for details.

- `timer` refers to an event that triggers after after some time has elapsed or
  an absolute time. Timers are handled by the event loop. See [RFC 0012] for
  details.

- `sleep` refers to the [`sleep(time)`] method that suspends the execution of
  the current fiber for some time. It creates a non cancelable timer in the
  event loop.

- `timeout` refers to the proposed ability to suspend the execution of a fiber
  until it is explicitly resumed (canceled timeout) or some time has elapsed
  (expired timeout). It would create a cancelable timer in the event loop.


# Guide-level explanation

Consider a mutex with the ability to try to lock and give up after some time has
passed.

On failure to acquire the lock, the current fiber shall add itself into a
waiting list (private to the mutex), and arm a cancelable timer. For reasons
explained in the [Rationale section](#rationale) below, we need a cancelation
token to safely cancel the timeout, and thus need to save both the current fiber
and the cancelation token to the mutex' waiting list. The timer itself shall be
handled by the event loop implementation (see the [Reference
section](#reference-level-explanation)).

When the lock is released, the mutex shall try to wake a waiting fiber. We can't
enqueue the fiber directly, because the timer may have expired and the fiber
already been enqueued. We must prevent this situation to ensure that the fiber
is only resumed once.

To solve this, we introduce a rule: the one that can cancel the timeout is the
one that must enqueue the fiber (it owns the fiber). Both the mutex and the
event-loop must try to cancel the timeout using the cancelation token (created
by the lock method). On success the mutex must enqueue the fiber, on failure it
simply skips the fiber (another fiber or thread already enqueued it) and the
mutex shall try to wake another waiting fiber instead.

When the suspended fiber is finally resumed, it must verify the outcome (expired
or canceled) and act accordingly:

- If the timeout expired, the fiber must remove itself from the mutex waiting
  list and can return an error or raise an exception for example.

- If the timeout was canceled, then the fiber was manually resumed by the unlock
  method and shall try to acquire the lock again. On failure it would add itself
  back into the waiting list and arm another timeout for the remaining time.

The feature is actually split in two steps:

1. concurrent cancelation-token resolution, aka decide who wins;
2. timeouts, built on top of that resolution mechanism.

## Cancelation-token resolution

We introduce the `Fiber::CancelationToken` struct for wrapping the atomic value
and to represent the cancelation token as an opaque type (you can't tamper with
the value).

We introduce a couple methods to create the cancelation token, and to resolve
it:

- `Fiber#arm_cancelation : Fiber::CancelationToken`

  Sets the flag and increments the value of the atomic for a `fiber`.
  Invalidates every previously created tokens.

  Returns the cancelation token (aka the new atomic value) that the caller can
  use to resolve who will resume the fiber.

- `Fiber#try_cancel?(token : Fiber::CancelationToken) : Bool`

  Tries to unset the flag of the atomic value for a `fiber`. It must fail if the
  atomic value isn't `token` anymore (the flag has already been unset or the
  value got incremented). Returns true if and only if the atomic value was
  sucessfully updated, otherwise returns false.

  On success, the caller must enqueue the fiber.
  On failure, the caller musn't enqueue the fiber.

The `Fiber::CancelationToken` also has a special `.unarmed` constructor to
create an unarmed token that never resolves. It can be used to avoid a nilable
token of 16 bytes when the struct only needs 4 bytes.

## Cancelable timeouts

We introduce the `Fiber::TimeoutResult` enum with two values: `CANCELED` and
`EXPIRED`. We could return a `Bool` but then we'd be left wondering whether
`true` means expired or canceled.

We also introduce two variants of a timeout method:

- `Fiber.timeout(duration : Time::Span, token : Fiber::CancelationToken) : Fiber::TimeoutResult`
- `Fiber.timeout(deadline : Time::Instant, token : Fiber::CancelationToken) : Fiber::TimeoutResult`

  Delegates to the event loop to suspend the calling fiber and eventually resume
  it when the timeout expires if it hasn't been canceled already.

  Returns `CANCELED` if the timeout was canceled.
  Returns `EXPIRED` if the timeout expired.

  All the details to add, trigger and remove the timer are fully delegated to
  the event-loop implementation.

  The two variants use different time: one takes a `duration`, that is how long
  to wait since the monotonic now, the other waits until `deadline`, an absolute
  monotonic time, is reached.

  If the `duration` is negative or `deadline` is already in the past, then the
  timeout acts as `Fiber.timeout(0.seconds)`: it enters the event-loop, the
  fiber might yield, and the cancelation `token` is resolved normally.

  Passing an unarmed cancelation `token` is invalid and raises an `ArgumentError`.

  The cancelation `token` may be resolved in parallel to the call to
  `Fiber.timeout`. The only impact is that the token may already be resolved and
  the timer won't expire, and the method operates normally.

# Rationale

The complexity of a cancelable timer over a simple sleep is that the cancelation
leads to synchronization issues. For example, multiple threads may try to cancel
a timeout at the same time while another thread is trying to process the expired
timer, and only one of these shall resume the fiber. We also need to report
whether the timer expired or has been canceled.

A straightforward solution is to use an atomic: the fiber sets the atomic before
suspending itself, then any attempt to enqueue the fiber must be the one that
succeeds to unset the atomic. This can be achieved with an `Atomic(Bool)` for
example (`#set(true)` then `#swap(false) == true`).

The atomic could be a property on `Fiber`, it's easily accessible to anything
that already knows about it, be it a waiting fiber in a mutex or a waiting timer
event in the event loop. The problem is that there is no telling if the timeout
changed in between. This is more commonly known as the ABA problem.

The common solution is to increment the atomic value on every attempt to change
the value using compare-and-set (CAS). If the atomic value didn't change, the
CAS succeeds, and the timeout is succesfully resolved. Other attempts will fail
because the value changed, so even if the timeout is set again, the value will
have been incremented and the CAS will always fail. Albeit, the counter will
eventually wrap, but after so many iterations that we shouldn't hit the ABA
issue in practice. For example, an UInt32 word with a 1 bit flag would need
2,147,483,648 iterations. See [Unresolved questions](#unresoled-questions) for
more details.

The counterpart is that every waiter and timer event must know the current
atomic value (thereafter called `cancelation token`) to be able to resolve the
timeout. I believe this is an acceptable trade off.

> [!NOTE]
> Alternatively, we could allocate the atomic in the HEAP, but then every
> timeout would depend on the GC, and we'd still need to save the pointer for
> every waiter and timer. We can't store it on `Fiber` because we'd jump back
> into the ABA problem.

For our use case, we can rely on a few properties to choose the best atomic
operation:

1. The fiber can only be suspended once at a time, and can thus only be waiting
   on a single timeout (or a sleep) at a time. Last but not least, only the
   current fiber can decide to create a timeout (a third party fiber can't).
   Hence we can merely set the value when setting the timeout (no need for CAS).

2. The flag is enough to prevent multiple threads to unset the timeout in
   parallel, however we must increment the value when we *set the timeout again*
   to prevent another thread from mistakenly unset the new timeout. Hence
   setting the timeout must increment the value, but resolving can merely unset
   the flag.

> [!TIP]
> To keep the flag and the increment in the same atomic value, we can use an
> UInt32 value, use bit 1 for the flag, so 0 and 1 denote the unset and set
> states repectively, and use bits 2..32 to increment the value, thus adding 2
> to do the increment—with more flags we'd shift the increment by 1 bit.
>
> Setting the timeout must get the atomic value, set the first bit and increment
> by 2 (wrapping on overflow): `token = (atm.get | 1) &+ 2` while resolving the
> timeout shall unset the first bit: `token & ~1`.


# Reference-level explanation

The `Fiber` object holds the atomic value as an instance variable. The rest of
the implementation follows the [Rationale section](#rationale) and the [Guide
section](#guide-level-explanation).

Each `Crystal::EventLoop` implementation must implement one method:

- `Crystal::EventLoop#timeout(deadline : Time::Instant, token : Fiber::CancelationToken) : Fiber::TimeoutResult`

  The event loop shall suspend the current fiber until the absolute `deadline`
  (as per the monotonic clock) is reached, in which case it returns `EXPIRED`.
  If it was interrupted before the deadline is reached, it returns `CANCELED`.

  When processing the timer event, the event loop must resolve the timeout by
  calling `fiber.try_cancel?(token)`. In theory it should only enqueue the fiber
  iff it returned true and skip the fiber otherwise. In practice, there might a
  race condition (the timer is canceled while the event loop is processing the
  timer) so the event loop is free to behave as it requires, but it must
  guarantee that the method will only return once.


# Drawbacks

N/A


# Alternatives

An alternative to the whole feature could be to introduce lightweight abstract
channels. One such channel could have a delayed sent that would be triggered
after some duration. A select action could merely wait on this. Yet, such an
delayed channel might be implementable on top of the timeout feature presented
here. It actually feels more like a potential evolution for `select`.

Instead of `Fiber#try_cancel?` we could have `CancelationToken` keep the
fiber reference in addition to the cancelation token, and have a `#resolve?`
method to resolve the token. That would be more OOP and maybe allow  more
evolutions, but it would also make the token larger (pointer + u32 + padding) in
addition to duplicate the fiber reference that is likely to be already kept.


# Prior art

Most runtimes expose cancelable timers, directly (for example [timer_create(2)]
on POSIX) or indirectly through synchronization primitives (for example
[pthread_cond_timedwait(3)] on POSIX).


# Unresolved questions

With an UInt32 atomic, creating a cancelation token every microsecond will loop
after 35 minutes and 47 seconds. I'm not sure it will be an issue in practice
since only the fiber itself shall arm the timer, timers shall resolve before
the fiber is resumed, and the fiber shall do some cleanup on resume.


# Future possibilities

As a low level feature, we can use it to add timeouts a bit anywhere they'd make
sense. For example implement alternative methods that could timeout in every
synchronization primitive (`Sync::Mutex`, `WaitGroup`, ...).

The cancelation from multiple fibers and the timeout features will allow to
replace the custom timeout behavior for `select` expressions that requires many
allocations, shared data on `Fiber` and a specifc timeout behavior on every
event-loop implementation.

The I/O timeouts in the IOCP and Polling events loops (epoll, kqueue) can be
refactored to use the timeout feature, further simplifying these event-loops.

The current IOCP timeout feature is actually buggy in parallel environments, and
could be replaced with the new generic timeout feature.

[RFC 0007]: https://github.com/crystal-lang/rfcs/pull/7
[RFC 0012]: https://github.com/crystal-lang/rfcs/pull/12
[`sleep(time)`]: https://crystal-lang.org/api/1.17.1/toplevel.html#sleep(time:Time::Span):Nil-class-method
[timer_create(2)]: https://www.man7.org/linux/man-pages/man2/timer_create.2.html
[pthread_cond_timedwait(3)]: https://www.man7.org/linux/man-pages/man3/pthread_cond_timedwait.3p.html
