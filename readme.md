# NBA MVP Voting

This repo contains the notebooks used to collect and process data from Basketball Reference to figure out if NBA MVP voting has gotten more concentrated over time.

## Environment

Packages for the notebooks in this repo are managed through a [Pixi](https://pixi.sh/) environment. You can install all dependencies by running `pixi install`.

## Notebooks

[mvp_vote_distribution.ipynb](mvp_vote_distribution.ipynb) is where all of the data collecting and processing happens. It creates three CSVs so you only have to collect data once: [mvp_votes_by_year.csv](mvp_votes_by_year.csv), [roy_votes_by_year.csv](roy_votes_by_year.csv), and [coy_votes_by_year.csv](coy_votes_by_year.csv).