# Flex-Fit

An Android workout app in Kotlin. Pick a workout, work through the exercises one at a time, and see what you did afterwards.

## What is in it

- Home screen with three entries: start a workout, open the BMI calculator, open history.
- Workout screen steps through a fixed list of bodyweight exercises, jumping jacks, wall sit, push ups, abdominal crunches and so on, and tracks which ones are done.
- Finish screen at the end, and a confirmation dialog if you try to leave a workout part way through.
- BMI calculator: height in cm and weight in kg, showing the BMI to two decimals with the matching category.
- History screen listing finished workouts by date.

## How it is built

- Kotlin, one activity per screen, ViewBinding for the layouts.
- Room for history: `HistoryDatabase`, `HistoryEntity`, and `DaoHistory` with a suspend insert and a `Flow` of dates.
- The database is created once in `WorkoutApp`, an `Application` subclass.
- The exercise list comes from `Constants.defaultExerciseList()`, each item an `ExerciseModel` with an id, a name and a drawable.
- minSdk 21, compileSdk 33.

## Running it

Open the project in Android Studio, let Gradle sync, and run on a device or emulator with Android 5.0 or newer.

```bash
./gradlew assembleDebug
```

There is no backend. Everything stays on the device.
