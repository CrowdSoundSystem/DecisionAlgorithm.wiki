# Overview
The algorithm runs off of multiple smaller computations that act together to give a final result. The pieces of the algorithm are as follows:
* Counting Module
* Voting Module
* Tier Module
* Generation Module

To run an iteration of the algorithm you simply run the `run()` command. This does the following in order:

1. Fetch the latest music data from DB
2. Run data through Counting Module
3. Run data through Voting Module
4. Run data through Tier Module
5. Run data through Generation module and obtain next set of songs to play
6. Queue the next set of songs on the DB
