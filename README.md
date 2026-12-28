# Tic-tac-toe robot

A myCobot 280 robot arm that plays tic-tac-toe against you on a real board. I built it for a robotics systems course at Arizona State in fall 2023.

## How it works

1. A camera watches the board. Two markers tell the program where the board sits relative to the arm.
2. You place a blue piece and press the space bar. OpenCV finds the piece by color and works out which square it's in.
3. A minimax search picks the robot's best reply.
4. The arm picks up a piece with its suction pump and places it on that square.

## Run it

You need a myCobot 280 with a suction pump, a camera above the board, and Python 3 on Linux or Windows. The code uses camera marker functions that OpenCV removed in version 4.7, so install an older one.

```
pip install "opencv-contrib-python<4.7" "numpy<2" pyserial pymycobot
python tic_tac_toe.py
```

Press the space bar after each of your moves, and Esc to quit. The arm positions in `move()` match my setup, so adjust them for yours before running it.

## What's in here

- `tic_tac_toe.py`: the vision, the game logic and the arm control
- `portal/` and `web_robot/`: the start of a Django login portal. It isn't finished or connected to the game.
- `Final_Project.docx`: my course report

## Credits

The camera calibration and arm setup are adapted from Elephant Robotics' [AiKit sample code](https://github.com/elephantrobotics/aikit_V2). The board detection, game logic and piece placement are mine.
