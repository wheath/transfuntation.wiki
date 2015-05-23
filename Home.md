Welcome to the transfuntation wiki!

# Overview
The Oahu Transit Services, Inc. is currently using a piece of software called Hastus from a company called Giro that accepts a proposed schedule along with rules and then optimizes it.  There are roughly 500 buses that Oahu Transit Services must schedule.  This is accomplished using 12 people who will call drivers when special instructions are necessary.  TheBus (short for the Oahu Transit Services) is working with a team from Berkley to assist with the problem of Bus bunching.  They bought low cost tablets that simply tell drivers green for go and red for slow down to help prevent bunching.  Other issues that can occur are when a bus gets too full it will simply skip all the stops until it empties.  There are three kinds of buses:

* Express Buses (skip a bunch of stops)
* Hub Buses (go in a circle and connect to others buses)
* Regular Buses (stop at all bus stops)

The current algorithm does not use the amount of passengers on the buses in its scheduling algorithm.

There are holiday schedules as well as regular schedules.  

#Goals

Issues arise when you have roughly 400,000 people in Waikiki who need to go places and there is a lot of traffic etc...  If a bus can only hold 50 people, this becomes a major logistical problem.

#Proposed Solution

Create a game that uses historical and realtime data of TheBus and have the game player develop an algorithm using rules that creates a schedule that is then run through a simulation.  The game is scored by optimizing the following:

* Maximizing the passenger load
* Adhering to a schedule (ex: arriving at a stop every 15 minutes)
* Minimizing the # of miles driven