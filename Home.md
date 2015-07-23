The algorithm runs off of multiple smaller computations that act together to give a final result. The pieces of the algorithm are as follows:
* [Counting Module](https://github.com/CrowdSoundSystem/DecisionAlgorithm/wiki/Counting-Module)
* [Voting Module](https://github.com/CrowdSoundSystem/DecisionAlgorithm/wiki/Voting-Module)
* [Tier Module](https://github.com/CrowdSoundSystem/DecisionAlgorithm/wiki/Tier-Module)
* [Generation Module](https://github.com/CrowdSoundSystem/DecisionAlgorithm/wiki/Generation-Module)

All of the modules use a set of settings as decribed in [Decision Settings](https://github.com/CrowdSoundSystem/DecisionAlgorithm/wiki/Decision-Settings).

To run an iteration of the algorithm you simply run the `run()` command. This does the following in order:

1. Fetch the latest music data from DB
2. Run data through Counting Module
3. Run data through Voting Module
4. Run data through Tier Module
5. Run data through Generation module and obtain next set of songs to play
6. Queue the next set of songs on the DB