. For example async_hooks based domain module use uncaughtException to handle domain errors and this is so bad as it should always exist the process
here’s native implementation of nodejs domain which is already based on async_hooks  https://github.com/nodejs/node/blob/master/lib/domain.js
lib/domain.js
```
// Copyright Joyent, Inc. and other Node contributors.
//
// Permission is hereby granted, free of charge, to any person obtaining a
// copy of this software and associated documentation files (the
Show more
<https://github.com/nodejs/node|nodejs/node>nodejs/node | Added by a bot

basically the module should be sitting somewhere in dev middleware
even a simple require may active all those modules hooks
BTW: your github link is broken in the module


You bring up so many things that deserve some comments... :wink:

Q) You seem to use a lot of modules in `awesome-error-handler` and they pull tons of stuff that should not be there in prod as it will affect app performance and stability.

A) Did you look at the [`package.json`](https://github.com/ChrisCinelli/awesome-error-handler/blob/master/package.json)?
I wrote about [other art and resources](https://github.com/ChrisCinelli/awesome-error-handler#other-art-and-resources) in the `README.md`. Things for inspiration and to keep in mind. But most of them are not used.


Q) Why do you use `async_hooks`? `async_hooks` based domain module use uncaughtException to handle domain errors and this is so bad as it should always exist the process...

A) First let's talk about `async_hooks`

I wrote that today if you wanted to manage async trace you would use it but I am not using `async_hook` at the moment. I use [`trycatch`](https://github.com/CrabDude/trycatch) that uses [domains](https://nodejs.org/api/domain.html). Notice `trycatch` is a npm module, not the Javascript syntax `try...catch`.  

[`trycatch`](https://github.com/CrabDude/trycatch) came out when `Promise` and `async`/`await` did not exist. New code should use `async`/`await` so it does not need a `trycatch` to mange exceptions. But since the old code with async callback will stick around for a while `trycatch` will still save the day for a while. At least until the old domain API will keep working.

`trycatch` does 4 things: (1) hide domains complexity simplifying the syntax so the error handling of an async error looks more like synchronous `try..catch`, (2) collect long stack traces (if enabled), (3) colorize the stack trace with regex (but it is not completely accurate so I enhance it in `awesome-error-handler`'s code), (4) implement all the magic that make it work.

These are all super useful feature in the development cycle. Once I though what `trycatch` was doing was ugly but it has always simply just worked for me.

I understood that `async_hook` is the actual real possible replacement of domains.  But I am not sure what the practical advantages are yet.  For sure `trycatch` is currently not wrapping promises and [`long-promise `](https://github.com/mvaldesdeleon/long-promise) seems a good implementation for long stack traces in promises based on `async_hook`. I think that it should be integrated with `trycatch` so `async_hook` can actually made it in the code.


When you says *"async_hooks based domain module use uncaughtException to handle domain errors  and this is so bad"*, I think we need to make more clear what is going on.  It is not intercepting `uncaughtException` that is bad in itself. What it is really bad is leaving the process running if an exception is not properly handled because some resources may be left in an inconsistent state. And that can cause memory leaks and all other kind of resources' leaks, etc.

My understanding of domains is that the "old" native domains, even if they were not directly using `process.on(`uncaughtException`,...`, they were actually able to prevent unhandled errors to crash the server. At the very least, one of the reason `domains` exists is help developers to "clean up" before the process exited. In the same "old" native implementation, an error in an async call in a function that is run in a domain can be intercepted and it will NOT not cause termination of the process. 

That is a feature and if the engineering team is good with handling errors and detecting their own exceptions, with `trycatch`, they can recover from async errors in callbacks as they can now do with promises and `async`/`await`.

What create an even BIGGER problem is when people write code that "swallow errors" and leave no trace that something bad happened. That by the way can still be done synchronously and unfortunately I saw a bunch of code around doing it:
```
try {
 // A bunch of code here, or *WORSE*, a call to a no trivial function
} catch (err) {
 // No logging err and continue as nothing happened
}
```
Good luck to be able to find about an error in the sync function call ☹️.

So I understand that when there is an async exceptions of a type that the developer does not know how to handle, the process should be shut down and a new one should be started by the cluster in production. That can still happen but it is probably ok, to have the error bubble to the middleware, capture the trace, log it and THEN shut down the process. That will make finding errors in production so much easier!


Q) This module should be only active as a middleware on a development because even a simple require may active all those modules hooks... Is not that bad for production?

A) I would like to make of `awesome-error-handler` a middleware module that wraps `awesome-error-handler` that is ready for *BOTH* development and production.  I did not have the time to write in the README the strategy and the difference between development and production mode. The behavior is quite different. In short: in production you want to log the full stack of the error, show a user friendly error or redirect the user to an error page and probably like we talked above, shut down the process.

`awesome-error-handler` in the current implementation `trycatch` can be turned off and it is supposed to be *optional*.  I am planning for safety to keep it off by default in production environments.

However, long stack traces are *VERY useful* for debugging errors. Adam Crabtree, the author of `trycatch`, was running `trycatch` in production at Linkedin. I talked with him about the whole error handling situation in the past. When the long stack traces were enabled, they were getting a ~10% degradation in performances if I remember correctly. Ideally I would like not to have that hit in performance and having long stack traces always on (after testing that it is stable in prod). But if it is not possible, I would like to make possible at least to turn long stack traces on using a switch so if there is a production problem, you can see what it is really causing the error.