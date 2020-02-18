# File Structure

## Primary Files

* generate.py - simulation realizations from common signals (deterministic, ARUMA, noise)
* fit.py - fit a model to a realization
* forecast.py - forecast based on a given realization and model
* decompose.py - decompose signals such as removing removing types of signals from a realization. An example would be `tswge::artrans`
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

* Noise - Generator for noise
* ARIMA - Generator for ARUMA (ARIMA with seasonality) class signals.
* Linear - Generator for linearly deterministic signals.
* Sinusoidal - Generator for sinusoidal deterministic signals.

### Functional

* noise - Generate sequential noise from a random normal
* linear - Generate linear signal plus noise.
* sinusoidal - Generate sinusoidal signal plus noise.
* arima_with_seasonality - Simulate a realization from an ARIMA with seasonality characteristic.
* arima - Simulate a realization from an ARIMA characteristic.
* arma - Simulate a realization from an ARMA characteristic.

## factor

factor will just work with TS factors

* multiply - multiply together polynomials
* table - create a factor table given polynomial
* poly_to_string - convert polynomial to full string representation
* roots_in_Unit_circle - check if any roots of a polynomial are in the unit circle
* TSPolynomial - container for a polynomial