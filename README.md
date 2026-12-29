# Demand-Factor-Aware Retail Store Inventory Optimization Using PSO

An interactive web system that uses Particle Swarm Optimization (PSO) to find the daily stock level with the lowest total inventory cost. ISP611 group project.

## How to run

Download all the files into one folder and open `index.html` in a browser. Nothing needs to be installed.

## Fitness function

Total cost = Holding Cost + Stockout Cost + Demand-Factor Penalty

- Holding Cost = I x H
- Stockout Cost = max(0, D - I) x S
- Demand-Factor Penalty = R x P x max(0, D_surge - I)
- R = (Promotion + Weather + Season) / 3
- D_surge = D x (1 + 0.5 x R)

I = inventory level, D = demand forecast, H = 2, S = 10, P = 10

## Files

- `index.html`: the system (screens, PSO and charts)
- `data.js`: the 73,100 dataset records
- `three.min.js`: Three.js library (MIT License), used for the 3D rack

## Dataset

Retail Store Inventory Forecasting Dataset, from Kaggle.