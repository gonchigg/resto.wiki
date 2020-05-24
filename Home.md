# Main working idea
There are two main objects, Queue and Resto which handle all about each.
## Main classes initialization
These are initialized at the opening of the shop with the following commands.
```python
import Resto    # Where main classes Resto and Queue are defined
import Tree     # Important module used for calculating probabilities efficiently
import datetime # module for handling time values


resto = Resto.load_resto() #Loads all Tables and their current status.
queue = Resto.load_queue() #Loads all the Clients and the Queue status.
```
## Behaviour of Clients and Tables
After initializing the resto and the queue, the behavior of the clients arriving and the time they stay on the tables is pre-calculated. This is done in the following two lines.
```python
#Both arrivals and departures are simulated statistically following defined probability functions
queue.arrivals_register = Resto.giveme_arrivals(resto.tables) #Arrivals are simulated and store in the queue.
resto.departures = Resto.giveme_departures(resto)             #Departures of the tables is simulated and store in resto.
```
## Main loop and simulation
After the current state of the resto and queue is loaded it starts the simulation. It loops overtime advancing **step** minutes.
```python
now = datetime.datetime.today() #current time
while now < now_max:
    # ... do simulation
    # ... calculate probabilities
    now += datetime.timedelta(minutes=step) #advance step minutes
```
### Simulation
The simulation has three main events, the arrival of new clients at the queue, the departure of clients that were arranged in tables, and the sit of clients who were at the queue and a new space has been created for them.
```python
queue.update_arrivals()   #See if new clients have arrived to the queue.
resto.update_departures() #See if any of the clients that where sit have departure.
resto.update_sits()       #Sit the clients in the queue who have a free space for them.
```
### Calculating probabilities
The calculation of probabilities is done by having the current state of the resto, knowing the histogram of times that persons stay en tables, and evaluating all the possibles ways of siting the clients in the resto.

