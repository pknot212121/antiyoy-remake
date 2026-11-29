# Antiyoy-Clone

## About
All fans of the game Antiyoy by Yiotro probably know how hard and punishing bots can be in that game.
This project is an attempt to check if these bots can be surpassed using Reinforcement Learning. We made a faithful copy of the game in OpenGL and C++ and then we used it as an enviroment to train bots using Q-learning. 

## Accessibility

In the Antiyoy directory we included executables for both windows and linux (should also work for mac).
There is also a config.txt file there to change parameters of the game.

## Build

You can also build the game yourself. It should pretty simple with cmake with all dependencies already included in the source code.
It only compiles on g++ and MinGW. 
```
cmake -B build -G Ninja -DCMAKE_CXX_COMPILER=g++
cmake --build build
./build/anti
```

## Controls

While inside the game you can use the following controls:

| Key     | Action                                |
|---------|---------------------------------------|
| WASD    | Controls to move through the game map |
| ENTER   | End the turn                          |
| SCROLL  | To change the size of the map         |
| F       | Toggle to fullscreen (off by default) |
| 1,2,3,4 | Place soliders of different tiers     |
| 5       | Place a farm                          |
| 6,7     | Place a towers of different tiers     |
| LMOUSE  | Choose a tile                         |


## Config

There are two basic configuration templates. The first one is:

```
width height
seed
min_province_size max_province_size
player_markers
maximum_turn_times
tcp_port
python_program_name python_program_ip
port_discovery
```
The player markers can be:
L - localPlayer (playing on hotseat)
B - AI bot
N - networkPlayer (connected via LAN)

With the example:
```
5 5
0
2 3
LLB
-1 -1 10
2137
receiver 127.0.0.1
2138
```
Seed 0 means random seed and -1 turn timer means unlimited turn timer.

The second template is meant for players joining the existing game via LAN and it looks like:
```
"net"
port_discovery
```

For example
```
net
2138
```
