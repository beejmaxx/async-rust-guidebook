# Spawning and Task Ownership

> Chapter placeholder: show how `tokio::spawn` changes `Send`, `'static`, result,
> and panic boundaries.

Primary question: why can an awaited future borrow locally while a spawned task
usually must own its captured data?
