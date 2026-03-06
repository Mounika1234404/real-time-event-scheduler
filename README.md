# Real-Time Event Scheduling System using Segment Trees

## Overview

This project implements a **real-time event scheduling system** that efficiently manages tasks on a timeline using the **Segment Tree data structure with Lazy Propagation**.
The system allows users to schedule events, detect conflicts, find available time slots, and perform bulk rescheduling operations efficiently.

The project demonstrates how advanced data structures can be applied to solve real-world scheduling problems such as event management, process scheduling, and resource allocation.

---

## Features

* Add and remove scheduled tasks
* Detect overlapping events
* Find the next available time slot
* Efficient event scheduling using Segment Trees
* Bulk rescheduling using Lazy Propagation
* Interactive GUI visualization for timeline and tasks
* Priority-based task management

---

## Technologies Used

* **Java**
* **Swing GUI**
* **Segment Tree Data Structure**
* **Lazy Propagation Algorithm**

---

## How it Works

The system represents the timeline as a sequence of discrete time units.
A **Segment Tree** is constructed over this timeline to efficiently handle range queries and updates.

Each node in the segment tree stores information about:

* Task occupancy
* Available time slots
* Priority and scheduling metadata

Operations such as scheduling tasks, detecting overlaps, and finding free time slots are performed in **O(log n)** time.

---

## Project Structure

* `SegmentTree` – Handles range queries and updates
* `SchedulerModel` – Manages tasks and scheduling logic
* `Task` – Represents individual scheduled events
* `TimelinePanel` – Visualizes tasks on the timeline
* `RealTimeScheduler` – Main GUI application

---

## How to Run the Project

1. Clone the repository

```
git clone https://github.com/your-username/repository-name.git
```

2. Navigate to the project folder

```
cd repository-name
```

3. Compile the program

```
javac RealTimeScheduler.java
```

4. Run the application

```
java RealTimeScheduler
```

---

## Applications

This system can be applied in:

* Event and meeting scheduling systems
* Operating system process scheduling
* Cloud resource allocation
* Task management platforms
* Real-time scheduling environments

---

## Learning Outcomes

* Understanding Segment Tree data structure
* Implementing Lazy Propagation for efficient updates
* Applying data structures to real-world scheduling problems
* Building interactive GUI app
