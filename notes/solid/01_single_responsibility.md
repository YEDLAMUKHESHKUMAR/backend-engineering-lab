# S — Single Responsibility Principle

## Core Idea

A class should have one reason to change
"Reason to change means" = who would ask you to modify this?

## The Violation

- One class handling User data + DB persistence + Email notification
- Three different concerns, three different reasons to change

## The Fix

- User → represents identity and data
- UserRepository → handles persistence
- UserNotificationService → handles communication

## Question

You're building a Rate Limiter class. Someone suggests adding a method
log_rejected_request() directly inside the RateLimiter class — so when a request is rejected, it logs it right there.
Does this violate SRP? Why or why not? What would you do instead?

## Answer

Yes it violate SRP becoz

RateLimiter has one job — decide if a request is allowed or not.
Logging is a separate concern. If log format changes, if you switch to JSON logs, if you add a new log destination — none of that should ever touch RateLimiter.

## Fix

Create another class for logging and then add log_rejected_request() method inside it.
