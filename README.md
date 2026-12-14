# AstroMesh dispatch demo

A browser simulation of peer-to-peer task scheduling between satellites from different operators. There is no relay satellite and no central controller: satellites bid for each other's computing jobs.

**Live version:** https://rozaber.github.io/astromesh-demo/

![Dispatch console with a task in flight](screenshots/dispatch.png)

## Run it

Open `index.html` in any modern browser. There is no build step and it works offline.

Add `?warm=600` to the address to start with tasks already running.

## What it shows

- 20 satellites from 5 operators orbit a globe you can drag to rotate.
- A satellite with a job calls for bids from every satellite within two hops.
- Each neighbour answers with a bid (time to finish, cost) or declines because of low battery, a full queue, or a contact window that is too short.
- The best bid wins and the raw data hops over. The answer then returns to the requester, wherever it has flown to. With no route, a satellite holds the answer and forwards it later.
- Computing on board and going through a ground station are priced as two more options, so the ground wins when a station is overhead.

![Dispatch board after several tasks](screenshots/board.png)

## Controls

| Control | What it does |
| --- | --- |
| Launch task, or `L` | Starts a task from the selected observation satellite, or a random one |
| Fail the worker, or `F` | Takes the winning satellite offline; the requester re-announces the task |
| Fail selected satellite | Takes the satellite you clicked offline, or restores it |
| Pause, or `Space` | Pauses and resumes the simulation |
| x30, x60, x120 | Sets the simulation speed |

Click a satellite in the view or in the fleet strip to select it. Click a row on the dispatch board to see its bids.

## Note

This is a simulation with assumed parameters. It does not use real satellite data.
