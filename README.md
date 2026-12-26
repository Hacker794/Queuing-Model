# Queueing at supermarket tills

How much time does a second till save as a shop gets busier? [The Python simulation](queuingmodel.py) compares a single queue feeding one till (M/M/1) or two tills (M/M/2). Both models measure **time from arrival to completion**, including service.

## What changes with a second till?

Each till serves an average of two customers per minute. At 1.9 arrivals per minute, a single till is busy 95% of the time. The expected time in the system reaches **10 minutes**, compared with **about 39 seconds** for two tills.

| Arrivals per minute | One till | Two tills |
| ---: | ---: | ---: |
| 1.0 | 1.00 min | 0.53 min |
| 1.4 | 1.67 min | 0.57 min |
| 1.6 | 2.50 min | 0.60 min |
| 1.8 | 5.00 min | 0.63 min |
| 1.9 | 10.00 min | 0.65 min |

These are theoretical means, not recorded simulation results. The second till also doubles total service capacity, so the comparison does not isolate the effect of queue design alone.

## Run the comparison

```bash
python3 queuingmodel.py
```

Only the Python standard library is required. The first output block is for one till and the second is for two. The columns are arrival rate, theoretical mean time and simulated mean time, with both times in minutes. Each scenario simulates one million customers. Results vary because the script does not set a random seed.

## How the model works

Interarrival times and service times are independent exponential draws. Each customer starts service at the first available till, or immediately if a till is free. The simulation averages the difference between departure and arrival times.

For a single till with arrival rate $\lambda$ and service rate $\mu$, the expected time is $1/(\mu-\lambda)$ when $\lambda < \mu$. To obtain the expected time **waiting before service**, subtract the mean service time of 0.5 minutes from either column.

## Background

This project was completed as part of the Knull Work Experience Programme. The [Python toolkit](Python-Toolkit.py) contains the separate introductory exercises.

Dominic Ofili
