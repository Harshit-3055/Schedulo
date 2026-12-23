<img src="docs/banner.svg" alt="Schedulo. Your section's classes by day, with the time and room." width="100%">

An iPhone timetable for Computer Science students. Choose your section once, and it opens on today's classes.

## What it does

- Shows each class with its time and room
- Switches between days with one tap
- Remembers your section

## Run it

You need a Mac with Xcode and an iPhone or simulator on iOS 17.5 or later.

```sh
git clone https://github.com/Harshit-3055/Schedulo.git
cd Schedulo
open "Schedulo.xcodeproj"
```

## The timetable

Classes come from `Schedulo/schedule.json`, so the app works without internet. The file has 20 sections so far. The menu lists 48, and the others show no classes until they're added:

```json
{
  "schedules": {
    "CSE-1": {
      "Mon": [
        { "className": "PS", "time": "4:00-5:00", "venue": "C-LH-203" }
      ]
    }
  }
}
```

## Ideas for later

A reminder before each class, and loading the timetable from the internet so it can change without an app update.
