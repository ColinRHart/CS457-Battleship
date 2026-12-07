# CS 457 Final Project - Battleship

This project is a two player Battleship game using Python, TCP sockets and JSON messages. The server controls the boards, scores and turns. Sprint 5 adds reconnection so players can return to the game without losing progress.

## How to run

Requires Python 3 and Git. No extra Python libraries are needed.

On the server:
```bash
python3 server.py -p 8080
```
On each client:
```bash
python3 client.py -i server.hart.edu -p 8080
```
Run these commands from the code directory. The hostname resolves in the CML lab. For local testing use localhost instead.

To reconnect within 60 seconds:
```bash
python3 client.py -i server.hart.edu -p 8080 -r Player_1
```
Use Player_2 for the second player. The -h flag shows help, -i sets the hostname, -p sets the port and -r selects a saved player session.

## Repository structure

- Documentation - SOW, protocol, FSM, concurrency and AI prompts.
- code - Client and server source code.
- Server - CML topology and Sprint 4 and 5 packet captures.
- SPRINT 3 EVIDENCE.pdf - Gameplay evidence.
- sprint_4_network_report.pdf - Network verification.

## DEMO VIDEO LINK
https://youtu.be/w1MPF6NEXDI
