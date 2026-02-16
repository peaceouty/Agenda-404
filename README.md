# Agenda-404

# Project Overview
The Adaptive Dynamic Scheduling System is an intelligent scheduling engine built in Jac/Jaseci that optimizes how users allocate their time.

Unlike traditional calendars or to-do list applications that passively store tasks, this system functions as a decision engine. It automatically generates and continuously re-optimizes a weekly schedule based on:

Task priority

Deadlines

Hard constraints (classes, meetings, immovable commitments)

A personalized productivity profile

The system adjusts task duration estimates based on user strengths and time-of-day focus patterns, prioritizes high-impact work, respects immovable commitments, and provides explanations for scheduling decisions. Over time, it refines predictions using observed completion data.

The core vision is not to build an autonomous “AI secretary” that does everything, but rather a focused dynamic scheduling engine powered by contextual inputs. Email processing and integrations are designed to enhance scheduling context, not replace user control.

Primary objective:
Build a dynamic scheduler that intelligently organizes tasks using priority and constraints, and improves through adaptive profiling over time.

# Design Principles and Scope Control
To avoid excessive scope and maintain feasibility, the MVP focuses on two primary scheduling dimensions:

* Priority-based task ranking

* Constraint-aware time allocation

Additional integrations (email, course systems, etc.) provide contextual input to improve scheduling decisions rather than expanding into full automation of every productivity task.

# Core Features
*Dynamic Scheduling Engine (Primary Feature)*

The scheduler:

* Generates weekly schedules automatically

* Reorders tasks when priorities or deadlines change

* Respects hard calendar constraints

* Avoids time conflicts

* Adjusts task placements based on urgency and user productivity

* Scheduling inputs:

* Task priority

* Deadline proximity

* Estimated duration

* Hard constraints from calendar

Scheduling outputs:

* Conflict-free weekly plan

* Priority-aware placement

* Explanation metadata for each task

* This engine is the core product.

*Adaptive Productivity Profile*

The system maintains a user profile that includes:

* Subject or category strengths

* Time-of-day productivity patterns

* Historical completion times

The profile begins with reasonable default assumptions and improves incrementally based on real completion data.

Adjusted duration model:
Predicted time = Estimated time × User-specific multiplier

This ensures the scheduler adapts rather than assuming static task durations.

*Email Processing (Context Layer)* 

Email integration supports scheduling by extracting structured signals rather than attempting full automation.

Capabilities include:

* Overnight email summary

* Classification (Important, Read Later, Low Relevance, etc.)

* Identification of schedule-relevant content

* Deadlines

* Meeting proposals

* Action items

This reduces inbox overload (e.g., processing 50–100 emails/day) and feeds structured information into the scheduling engine.

Email processing supports the scheduler; it is not the primary product focus.
