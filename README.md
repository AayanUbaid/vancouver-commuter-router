# SkyRoute 🚇

SkyRoute is a Python-based metro routing program designed to help Vancouver commuters find the shortest route between different landmarks.

The program uses **graph search algorithms** to navigate the Vancouver metro network and can account for stations that are temporarily under construction.

## Features

* 🚇 Find the shortest metro route between two Vancouver landmarks
* 🔎 Uses **Breadth-First Search (BFS)** to find shortest routes
* 🌳 Uses **Depth-First Search (DFS)** to verify routes when stations are under construction
* 🚧 Handles metro stations that are temporarily unavailable
* 📍 Supports multiple metro stations for each landmark
* 🔄 Allows users to search for multiple routes in one session
* 🗺️ Displays the available landmarks and their corresponding choices
* ❌ Handles invalid landmark selections

## How It Works

The Vancouver metro system is represented as a **graph**, where:

* Each metro station is a **node**
* Connections between stations are **edges**
* BFS searches the graph to find the shortest route between two stations

For each selected landmark, SkyRoute checks the metro stations associated with that landmark and searches for possible routes between the starting and destination stations.

If stations are under construction, the program creates an updated version of the metro network that removes those stations before searching for a route.

## Algorithms

### Breadth-First Search (BFS)

BFS is used to find the shortest route between two metro stations.

Because each metro connection has the same cost, BFS guarantees the route with the fewest station-to-station connections.

### Depth-First Search (DFS)

DFS is used when stations are under construction to determine whether a possible route still exists between two stations.

If DFS cannot find a route for a particular pair of stations, that route is ignored and the program continues searching for alternatives.

## Project Structure

```text
SkyRoute/
│
├── main.py
├── graph_search.py
├── vc_metro.py
├── vc_landmarks.py
├── landmark_choices.py
└── README.md
```

### File Descriptions

| File                  | Purpose                                       |
| --------------------- | --------------------------------------------- |
| `main.py`             | Runs the SkyRoute application                 |
| `graph_search.py`     | Contains BFS and DFS implementations          |
| `vc_metro.py`         | Contains the Vancouver metro network          |
| `vc_landmarks.py`     | Maps landmarks to their nearby metro stations |
| `landmark_choices.py` | Contains the available landmark choices       |

## Example

```text
Hi there and welcome to SkyRoute!

We'll help you find the shortest route between the following Vancouver landmarks:

A - Vancouver Aquarium
B - Granville Island
C - ...

Where are you coming from? Type in the corresponding letter: A

Ok, where are you headed? Type in the corresponding letter: C

The shortest metro route from Vancouver Aquarium to ... is:

Station 1
Station 2
Station 3
Station 4
```

## Technologies

* **Python 3**
* Graph data structures
* Breadth-First Search (BFS)
* Depth-First Search (DFS)
* Dictionaries and sets
* Functions
* Recursion
* User input / CLI

## What I Learned

This project helped me practice:

* Working with graphs in Python
* Implementing and using graph-search algorithms
* Using dictionaries and sets to represent relationships
* Handling multiple possible routes
* Modifying graph data dynamically
* Structuring a Python program into multiple modules
* Building an interactive command-line application

## Future Improvements

Possible improvements include:

* Add a graphical user interface
* Display the route on an actual map
* Add travel time and distance
* Support weighted graph algorithms such as Dijkstra's algorithm
* Add more Vancouver landmarks and stations
* Improve input validation
* Add automated tests
* Allow users to enter station closures dynamically

## Running the Project

Clone the repository:

```bash
git clone https://github.com/your-username/SkyRoute.git
```

Navigate into the project:

```bash
cd SkyRoute
```

Run the program:

```bash
python main.py
```

## License

This project is intended for educational and learning purposes.
