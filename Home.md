## There are two main objects, Queue and Resto.
####These are initialized at the opening of the shop with the following commands.
```python
import Resto
resto = Resto.load_resto() #Loads all Tables and their current status.
queue = Resto.load_queue() #Loads all the Clients and the Queue status.
```
####After initializing the resto and the queue, the behavior of the clients arriving and the time they stay on the tables is pre-calculated. This is done in the following two lines.
```python
queue.arrivals_register = Resto.giveme_arrivals(resto.tables) #Arrivals are simulated and store in the queue.
resto.departures = Resto.giveme_departures(resto)             #Departures of the tables is simulated and store in resto.
```
####After the current state of the resto and queue is loaded it starts the simulation. It loops overtime advancing **step** minutes.
```python
now = datetime.datetime.today() #current time
while now < now_max:
    ... #do simulation
    now += datetime.timedelta(minutes=step)
```

