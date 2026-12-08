# Matrix Homeserver Decentralisation Working Group

This repository contains all documents and notes of the Matrix Working Group (WG) focused on promoting alternative Homeservers within the Matrix ecosystem.

> [!NOTE]  
> This Working Group is currently in the process of being migrated to be a formal working group. The location and name of this repository may change soon.

## Charter

The Matrix Homeserver Decentralisation Working Group promotes decentralisation across the Matrix network by helping users discover and join homeservers other than `matrix.org`.

The Working Group focuses on improving the onboarding experience across Matrix homeservers and clients. This may include developing technical solutions for homeserver discovery and selection, as well as proposing broader ecosystem improvements that make decentralised onboarding easier and more reliable.

## Expected outcomes

- A technical solution that helps users choose a suitable public homeserver.
- A Matrix.org Foundation-maintained list of trusted public homeservers.
- Clear, public criteria for inclusion on and removal from the trusted homeserver list.
- A transparent process through which homeserver operators can apply for inclusion.

## Ongoing responsibilities

The Working Group is responsible for maintaining The Matrix.org Foundation’s trusted public homeserver list and periodically reviewing the homeservers included on it.

## Working mode

The WG will hold regular meetings on *every first Monday of the month at 19:00 CET/CEST* to discuss progress, challenges, and next steps. Meeting notes will be documented and stored in this repository.

You can subscribe to the meeting event calendar with this iCal feed:

```
webcals://raw.githubusercontent.com/matrix-org/homeserver-decentralisation/refs/heads/main/meetings.ics
```

If you want to get involved, join a meeting or just follow our progress, feel free to join the [#homeserver-decentralisation:matrix.org](https://matrix.to/#/%23homeserver-decentralisation:matrix.org) room.

## Rough Roadmap

### Step 1

(This is where we are at the moment)

- Finalize a first version of a process to apply
- Populate initial list with a small amount of data from well-known servers
  - Criteria might not be that strictly layed out yet
- Implement a rudimentary Web Server Picker

### Step 2

- Start promoting the list (eg. reach out to homeserver operator communities)
  - Over time gradually tighten criteria
- Talk to client & server implementers (how might a client UX look)
- Iterate on the application process as a server admin (automating as much as possible)
- Iterate on the "consuming" of the list (integrate into clients, more formal list format)

### Step 3

- Start ~~supporting and~~ pushing guides and best-practices for server operators (_T&S Workgroup is already on this topic_)
- Work on making funding a homeserver easier.
  - Provide funding tools built in to/bolted on to matrix and/or Homeserver and/or clients
  - Lower resource requirements or build tools to manage and limit resource requirements
- Work on Account portability

## Out of Scope

The WG will not focus on the technical development of homeservers themselves, but rather on the onboarding experience and the ecosystem as a whole.

Additionally, the WG does not currently aim to assist in starting your own homeserver, but rather to promote existing alternative homeservers. See the "Other Useful Resources" section below for links that may help you in starting your own homeserver.

We also do not aim to come up with a system to publish every possible homeserver list. We rather focus on improving the onboarding experience for first time users and providing a clear policy for the Foundation's "trusted" server list. We will not maintain a comprehensive list of all public homeservers, but rather focus on promoting a select few that meet our criteria for inclusion in the Foundation's "recommended" server list.

## Repo Structure

- [`agenda/`](agenda/): Contains agenda items and meeting notes for upcoming WG meetings.
- [`meeting-notes/`](meeting-notes/): Contains notes from WG meetings.
- [`drafts/`](drafts/): Contains draft documents and proposals related to the WG's objectives.
- [`documents/`](documents/): Contains policies regarding the inclusion and removal of homeservers from the Foundation "trusted" server list.

So far, no other folders or files are present, but they may be added in the future as needed.

## Other Useful Resources

- https://muninn-hall.com
- https://www.chatons.org/en

Matrix relevant links:
- https://github.com/matrix-org/matrix-spec-proposals/issues/765
- https://github.com/matrix-org/matrix.org/issues/1570
- https://github.com/matrix-org/matrix.org/pull/2006
- https://matrix.org/try-matrix
