# ADR-18: Runtime on the PC

Status: decided by Nik on 9 December 2026 (D20).

## Decision

The Library runs on Nik's PC as Windows programs, with PostgreSQL in Docker Desktop. The programs are designed and built so that they can be moved into containers with little change, because a move to a NAS is planned.

## Rules that follow

1. One codebase starts the three processes (portal, sync service, workers) and the tag writer. A process is configured by environment variables and one settings file. The Windows registry is not used.
2. Code and data hold no drive letters. A place on disk is a named location in the settings (for example `audio_tagged`, `calibre_library`), and a path in the database is stored relative to its location.
3. Whatever belongs to the operating system is reached through an interface with a Windows implementation and a container implementation:
   - secrets: Windows Credential Manager, or a secrets file mounted into a container;
   - notifications: Windows notifications, or a message in the portal and by e-mail;
   - starting and stopping: the tray and Windows start-up, or a container entry point;
   - locks: advisory locks in PostgreSQL. Operating-system file locks are not relied on.
4. calibre is reached through its content server. The command line on the same machine is a second implementation of the same connector, used where the server cannot do a task.
5. A process keeps no state outside the database and its configured data folders, and writes its log to standard output. On Windows the tray collects the logs into files.
6. The tag writer is its own process behind a narrow interface (a job in, a result out). It can stay a Windows program while the other processes run in containers.
7. A Dockerfile and a compose file are in the repository from release 1. The pipeline builds the images and runs the test suite in them on Linux, beside the run on Windows, so the container route is tested with every change.
8. Every process has a health endpoint, used by the tray on Windows and by the container runtime later.

## Consequences

The installer, the tray and the updater are built for Windows and are replaced at the NAS move. The cost of that move is held down by rules 1 to 8. The speed of tag reads and writes through container file sharing is measured in release 0, so that the choice for the tag writer at the NAS move rests on a figure.
