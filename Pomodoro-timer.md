> **Version History:**
> - Will be introduced as part of v2.4.0

sleek can count the pomodori you have spent on a todo. A pomodoro is a focused work session followed by a short break, as described in the [Pomodoro Technique](https://en.wikipedia.org/wiki/Pomodoro_Technique). sleek keeps the count in the todo itself, using the `pm:` attribute, so the count stays in your todo.txt file.

<img width="1328" alt="Screenshot 2026-12-19 at 16 59 38" src="https://github.com/user-attachments/assets/49cd5123-6d09-4336-90c8-36aa7a201dfd" />

## Counting pomodori with pm:N

Add `pm:N` to a todo, where `N` is the number of pomodori you have already finished on it. For example, `Write report pm:4` means four pomodori are finished. `pm:0` is valid and means none are finished yet.

You can also set the count in the todo dialog. It has a picker with a tomato icon, which writes the same `pm:N` value.

## The start button and the count chip

When a todo has a valid `pm:N`, its row shows a chip with a tomato icon and the count. Next to the chip is a red start button with a timer icon.

- Click the start button to open the full-screen timer for that todo.
- Click the chip to filter the list by that count. For example, clicking the chip for `pm:4` shows only the todos with `pm:4`.

<img width="447" height="123" alt="Screenshot 2026-12-19 at 16 59 02" src="https://github.com/user-attachments/assets/cf4455db-79e1-4aaa-8c3c-927704ab3415" />

## The full-screen timer

The timer covers the window and dims the rest of sleek. In the middle is a box with:

- **The countdown.** It counts down the time for one pomodoro.
- **The ring.** A ring goes around the tomato icon and fills as the time passes, so you can see how far the run has gone.
- **The count.** The line below the timer shows how many pomodori are finished on this todo.
- **Pause / Resume.** The pause button stops the countdown. Press it again to resume from the same point.
- **End.** The end button opens the same end prompt as Escape (see below).
- **Run again.** When a run reaches 00:00, the pause button is replaced by a Run again button. It starts a new run at the full time.

Press Escape while the timer is open to open the end prompt. Clicking outside the box does nothing.

## Ending the timer

The end prompt asks whether you want to end the timer. It appears when you press Escape. The countdown waits while the prompt is open.

Ending from the prompt, or with the End button, closes the timer and writes nothing. The count does not change, and the todo is not updated.

## When a run reaches 00:00

When the countdown reaches 00:00:

1. The count in the todo goes up by one. For example, `pm:4` becomes `pm:5`.
2. The end sound plays.
3. An end notification appears (see below).

A start sound plays when a run begins. Resuming after a pause does not play it again.

Ending a run before 00:00 does not add a pomodoro. Only a run that reaches 00:00 counts.

## Editing a todo during a run

While a run is going, the row for that todo is locked. You cannot edit it in sleek until the timer ends.

If the todo text changes while the timer runs, sleek does not write the count when the run reaches 00:00. The edited text is kept as it is.

## The end notification

When a run reaches 00:00, sleek shows a notification with the title "Pomodoro timer" and the text "Pomodori spent on this task: N", where N is the new count.

The notification only appears if notifications are turned on in sleek's settings. Notifications are on by default. Some operating systems may also need permission for sleek to show notifications (see [Notifications and badges](https://github.com/ransome1/sleek/wiki/Notifications-and-badges)).

## Settings

The duration is set with the `pomodoroDuration` key in [sleek's config file](https://github.com/ransome1/sleek/wiki/User-data-folder-location). It is not in the user interface.

- **Default**: `25:00`

See [settings](https://github.com/ransome1/sleek/wiki/Settings) for all other options.
