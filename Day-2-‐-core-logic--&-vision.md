## Day 2 – Core Logic & Vision

### Goal
Design the brain of the app before coding.

### Habit Data Model
Habit:
- id
- name
- createdDate
- completedDates[]
- currentStreak
- totalPoints

### Reward & Streak Logic
- Habit done today → +10 points, streak +1
- Habit missed → streak reset, no points
- If totalPoints < 50 → distracting apps blocked
- Else → apps allowed

### Calendar Logic
- Green date → habit done
- Red date → habit missed
- White → future date

### Screen Flow
- Home Screen (habit list, tick, points)
- Add Habit Screen
- Calendar Screen
- Block Screen

### Notes
Laptop is low-end, so focus is on logic first.
This will help in faster coding later.



https://www.figma.com/design/NhEVNvf9AFzZFKJgj7FkXo/Untitled?node-id=1-1588&m=dev&t=gWmkZbfp8jOuwCPi-1