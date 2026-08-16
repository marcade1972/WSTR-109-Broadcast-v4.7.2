WSTR 109 Stardust OTR Radio --- Broadcast Automation Studio

WSTR 109 Stardust OTR Radio Studio is a Windows broadcast-automation
application built for running a continuous old-time-radio stream. It
manages program libraries, scheduled genre blocks, series introductions,
station IDs, commercials and short-form fillers, time-of-day greetings,
and WSTR's nightly branded programming.

Current release: v4.7.2 Beta --- Emergency Stability Hotfix
Station: WSTR 109 Stardust OTR Radio
Tagline: Timeless Stories, Endless Adventures

Created by: Marcus Draper
Email: stardustotr@gmail.com
Using C# and Visual Studio Code


What It Does

WSTR 109 Studio is designed to keep a 24/7 OTR stream moving while
making the library easy to expand and maintain.

Scans and manages an MP3 program library

Enables or disables individual series

Assigns multiple genres to a single series

Builds genre-based scheduled programming

Uses series-first fair rotation so very large collections do not
dominate

Avoids recently played series and episodes when alternatives are
available

Rotates custom Series Intro recordings

Supports Genre Intros, Station IDs, commercials, PSAs, and
short-form fillers

Supports WSTR nightly 7--10 PM Schedule Block Liners

Performs live-safe library scans without intentionally
interrupting current playback

Provides event logging, startup diagnostics, and schedule failsafes

Integrates with the station's broadcast/output workflow

v4.7.2 Highlights

Fairer program rotation

Older episode-level random selection could favor a series simply because
it contained far more episodes than its neighbors. The current scheduler
uses a series-first approach: it chooses among eligible series, then
chooses an episode.

Recent-history protection also reduces repetitive programming. The
current scheduled-selection logic remembers recent series and recent
episodes per series and relaxes those rules only when necessary to keep
the station moving.

Multi-genre series

A series can participate in several programming blocks without
duplicating its audio.

In Broadcast Library Manager, enter genres as a comma-separated
list:

Western, Adventure
Mystery, Suspense, Drama
Classics, Drama
Western, Crime & Detective, Adventure

The first genre remains the primary genre for backward compatibility;
the others are stored as additional scheduling genres.

Default library genres include:

Unassigned

Mystery

Suspense

Crime & Detective

Comedy

Western

Science Fiction

Drama

Adventure

Family & Variety

Classics

Holiday & Special

Live-safe library scanning

Library scans build a new snapshot in the background. The completed
snapshot is activated only after scanning finishes.

The scan does not intentionally stop, dispose, or reload the currently
playing audio, and the active on-air queue is not rebuilt simply
because library contents changed. New material becomes eligible at a
natural selection boundary.

If a scan fails, the existing in-memory library remains active.

Safer Series Intro management

The Series Intro Manager has been hardened after an earlier cleanup
issue.

SCAN SERIES LIBRARY inventories the library without intentionally
pausing current playback.

Scanning is not a delete operation.

Orphan cleanup is guarded against suspicious/incomplete scans.

Removing an individual intro moves it to _Removed Intro Backup
instead of permanently deleting it.

Operators should keep an independent backup of the complete Series
Intro library.

Important: Never run cleanup if the manager suddenly reports
zero---or an obviously incomplete number---of valid series.

Adding a New Series

Create a folder for the series inside the configured Programs
library.

Copy the cleaned/tagged episode files into that folder.

Open Broadcast Library Manager and run the library scan.

Confirm the new series appears and is Active.

Assign one or more genres.

Open Series Intro Manager and click SCAN SERIES LIBRARY.

Add the series' WSTR intro recordings and verify the intro count.

Example:

Programs/
├── Frontier Gentleman/
│   ├── Episode 001.mp3
│   ├── Episode 002.mp3
│   └── Episode 003.mp3
└── Have Gun Will Travel/
    ├── Episode 001.mp3
    └── Episode 002.mp3

Station Assets

Station Asset Manager organizes reusable WSTR-produced audio, including:

Station Assets/
├── Station IDs/
├── Commercials/
├── Genre Intros/
├── Series Intros/
├── Program Openers/
├── Program Closers/
├── Utility/
├── Emergency/
└── Schedule Block Liners/

Short-form material such as vintage spots, public-service announcements,
Believe It or Not, and Five Minute Mysteries can be used in the
Commercials/fill library when appropriate for the station clock.

Nightly 7--10 PM Programming

WSTR uses seven branded evening blocks:

Day         Block

Monday      Mystery Monday
Tuesday     Tuesday Variety
Wednesday   Western Wednesday
Thursday    Thursday Classics
Friday      SciFridays
Saturday    Saturday Showcase
Sunday      Sunday Golden Age

Each block can have multiple recorded bumpers stored under:

Station Assets/
└── Schedule Block Liners/
    ├── Mystery Monday/
    ├── Tuesday Variety/
    ├── Western Wednesday/
    ├── Thursday Classics/
    ├── SciFridays/
    ├── Saturday Showcase/
    └── Sunday Golden Age/

Keep the schedule-block title consistent with its liner-folder name.
Studio normalizes the names when matching them and rotates eligible
liners while avoiding an immediate repeat.

Starting the Station

Launch WSTR 109 Studio.

Verify the configured program and station-asset paths.

Press START BROADCAST.

Allow the automation engine to initialize.

Confirm audio is actually reaching the broadcast output.

On the current station installation, approximately 30 seconds of
startup initialization can be normal before the on-air audio begins.

v4.7.2 prioritizes starting the automation engine. Optional OBS or
browser startup failures are logged rather than intentionally preventing
the station automation from running.

Building

The project is a .NET Windows application.

dotnet restore
dotnet build

A successful Windows build is the authoritative compiler check for a
release package.

Operational Safety

The station library contains material that may be time-consuming or
impossible to recreate. Treat backups as part of normal station
operation.

Recommended practice:

Keep an independent backup of the complete Series Intro library.

Keep the latest known-good Studio ZIP before installing an update.

Back up schedules, library configuration, and custom station assets
before major changes.

Never use cleanup functions when scan results look incomplete.

Verify newly added material before deleting source copies.

After recording or rebuilding intros, back them up immediately.

Troubleshooting

Station appears offline after START BROADCAST

Allow the normal startup initialization period. If audio still does not
begin, preserve the Event Log before changing library settings or
rescanning.

Scan fails

The live-safe scanner should leave the existing in-memory library
active. Check the Event Log for LIVE-SAFE LIBRARY SCAN FAILED.

Same series plays too often

Confirm that several series are active and assigned to the scheduled
genre. The fair-rotation scheduler can only choose among eligible
material.

Series Intro Manager suddenly shows zero series/intros

Do not clean orphaned items. Verify the intro root path and program
library, preserve the existing files, and investigate the scan state
first.

Useful Log Messages

LIVE-SAFE LIBRARY SCAN STARTED

LIVE-SAFE LIBRARY SCAN COMPLETE

LIVE-SAFE LIBRARY SCAN FAILED

SCHEDULE BLOCK LINER

SCHEDULE FAILSAFE

These entries are especially useful when diagnosing library changes,
scheduled transitions, or unexpected playback behavior.

Project Status

WSTR 109 Studio is an actively evolving station-specific automation
system. v4.7.2 focuses heavily on broadcast stability, non-destructive
library maintenance, fairer rotation, and flexible programming
categories.

The operating principle is simple:

Keep the audio on the air first; make library changes safely
second.

WSTR 109 Stardust OTR Radio
Timeless Stories, Endless Adventures
