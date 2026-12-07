# Battleship code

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
