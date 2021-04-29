* Battle metrics do not add up
Current supported metrics for battles are:
    * `won_home_mean`: Home team has defeated away
    * `won_away_mean`: Away team has defeated home
    * `draw_mean`: Neither team won (episode limit reached) or both won due to defeating each other in the same time step
Due to the current implementation `won_home_mean `+ `won_away_mean` + `draw_mean` do not add up to `1.0` since draws are also counted to wins.