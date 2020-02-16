# File Structure

## Primary Files

* generate.py - simulation realizations from common signals (deterministic, ARUMA, noise)
* fit.py - fit a model to a realization
* forecast.py - forecast based on a given realization and model
* factor.py - analysis of factors
* plotting.py - plotting of realizations and 'true' functions
* API.py - any API abstractions

## Import Names

Use the following names as the API import name in the package __init__.

* generate as gen
* forecast as fore
* factor as factor
* plotting as plot

# API Structures

## generate

generate will provide both an OO API and a functional API.

### OO API

### Functional

