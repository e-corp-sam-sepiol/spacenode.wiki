# Host Scoring
Scoring hosts is a very important part of the Sia Network. Every host receives a score based on their participation. Hosts are ranked based on this score, so having a better score will allow you to receive more contracts than other hosts.

Score multipliers are applied based on various criteria. The higher the score, the better ranked a host is. Therefore, the higher the multiplier, the better (generally the highest multiplier is 1.0, though some criteria go higher).
> Sourced from https://siawiki.tech/host/scoring_system

## Uptime
Hosts are penalized for having less than 98% uptime. This allows for up to 14 hours per month of downtime, which is sufficient for restarts due to system updates, maintenance, and other reasonable temporary outages.

Exact uptime multipliers are as follows:

| Uptime >= | Score Multiplier | % Reduction in Score |
|:---------:|:----------------:|:--------------------:|
|    100%   |        1.0       |         None         |
|    98%    |        1.0       |         None         |
|    95%    |       0.91       |         -10%         |
|    90%    |       0.51       |         -50%         |
|    85%    |       0.16       |         -85%         |
|    80%    |       0.03       |         -97%         |
|    75%    |       0.005      |        -99.5%        |
|    70%    |       0.001      |        -99.9%        |
|    50%    |     0.000002     |       -99.9998%      |
> Sourced from https://siawiki.tech/host/scoring_system

## Storage Pricing
**_Storage pricing_** is one of the most important parts of the scoring process. Renters will obviously consider price as they select hosts, and this will be reflected in your score as such. Every time you cut your price in half, your score will go up by 16x. Storage pricing is a smooth function, so decreasing your storage cost by even 1% will have an impact.

**_Bandwidth pricing_** (both upload and download) are also taken into consideration in order to prevent a host from setting a low storage price and an astronomical bandwidth price. For example, a host setting a storage price of 100 `SPACE`/TB/month but an upload bandwidth price of 10,000 `SPACE`/TB would mean that a renter would end up paying 10,100 `SPACE` in order to upload their terabyte of data to the host over the first month.

**_Contract price_** is designed to cover the transaction fees incurred by the host, and is generally very low.

The last factor is the fees that renters pay on collateral, explained below in the Collateral section.

You should set pricing to take advantage of your excess resources. For example, if you have an uncapped gigabit connection, upload/download fees should be very low because higher bandwidth use doesn't cause a burden to you.
> Sourced from https://siawiki.tech/host/scoring_system

## Collateral
A host puts up collateral for each contract as a guarantee that they will complete the contract with the renter's data intact at the end. If the host does not successfully complete the contract, either by losing the renter's data or by not maintaining a target uptime, the host will lose the collateral they posted and it will be burned.
> Sourced from https://siawiki.tech/host/scoring_system

## Version Adjustment
Running an older version of the Hyperspace client will result in a lower score. Newer versions will have bug fixes, scaling improvements, and performance improvements. This was implemented to encourage hosts to stay up to date on their installations.

## Storage Remaining
Early in Sia's development, there was a problem with renters forming contracts with hosts that were low on space. This caused renters to form contracts but ultimately not be able to store data. Below 4 TB, hosts are penalized for having less space available (not total space - only free space).

Exact penalties for available space are:

| Storage Remaining <= | Score Multiplier | % Reduction in Score |
|:--------------------:|:----------------:|:--------------------:|
|         4 TB         |        0.5       |         -50%         |
|         3 TB         |       0.25       |         -75%         |
|         2 TB         |       0.125      |        -87.5%        |
|        1.6 TB        |      0.0625      |        -93.75%       |
|        800 GB        |      0.03125     |       -96.875%       |
|        400 GB        |     0.015625     |       -98.4375%      |
|        300 GB        |     0.0078125    |      -99.21875%      |
|        200 GB        |    0.00390625    |      -99.609375%     |
|        100 GB        |    0.001953125   |     -99.8046875%     |
|         60 GB        |   0.0009765625   |     -99.90234375%    |
|         40 GB        |   0.00048828125  |    -99.951171875%    |
|         20 GB        |  0.000244140625  |    -99.9755859375%   |
> Sourced from https://siawiki.tech/host/scoring_system

## Host Age
The longer a host has been around, the higher it's rank, as it's considered more trustworthy. New hosts are penalized as a result, but the penalty reduces relatively quickly. The penalty is calculated from the first date (block) the host announced itself.

Exact penalties for host age are:

| Host Age (Blocks)< | Host Age (Days)< | Score Multiplier | % Reduction in Score |
|:------------------:|:----------------:|:----------------:|:--------------------:|
|        6,000       |        41        |        0.5       |         -50%         |
|        4,000       |        28        |       0.25       |         -75%         |
|        2,000       |        14        |       0.125      |        -87.5%        |
|        1,000       |         7        |      0.0625      |        -93.75%       |
|         576        |         4        |      0.03125     |       -96.875%       |
|         288        |         2        |     0.015625     |       -98.4375%      |
|         144        |         1        |     0.0078125    |      -99.21875%      |

There are no penalties for hosts older than 41 days.
> Sourced from https://siawiki.tech/host/scoring_system

## Interaction Weight
Introduced on `version 1.3` of Sia. It correlates with the relative number of successful interactions between the host and the particular node that is scoring it. This parameter thus penalizes hosts with frequent downtimes or that don't have their wallet unlocked. The same host will have different values for each particular renter's database, as it depends on their particular history of interactions. It is calculated by the following formula:
```
Interaction weight = ((Successful interactions + 30) / (Total interactions + 31)) ^ 15
```
Some examples:

| % Successful interactions | Score Multiplier | % Reduction in Score |
|:-------------------------:|:----------------:|:--------------------:|
|            100%           |         1        |          -0%         |
|            99%            |       0.860      |         -14%         |
|            98%            |       0.738      |        -26.3%        |
|            97%            |       0.633      |        -36.7%        |
|            95%            |       0.463      |        -53.7%        |
|            90%            |       0.206      |        -79.4%        |
|            80%            |       0.035      |        -96.5%        |
> Sourced from https://siawiki.tech/host/scoring_system


