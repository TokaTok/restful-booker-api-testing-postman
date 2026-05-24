# Restful Booker API Testing Suite

This repository contains a Postman collection and environment for testing the public [Restful Booker API](https://restful-booker.herokuapp.com/).

## Project Overview

The goal of this project is to practice API testing using Postman by covering positive and negative scenarios for a booking API.

## Tools Used

- Postman
- JavaScript Postman test scripts
- Restful Booker API

## Features

- Happy path CRUD flow: authentication, create booking, get booking details, update booking, and delete booking
- Dynamic request chaining using Postman environment variables
- Automatic saving of `token` and `bookingId` during test execution
- Positive and negative test scenarios
- JavaScript assertions for status codes, response body fields, required fields, and returned data

## Files

- `Restful Booker Manual QA.postman_collection.json` — Main Postman collection
- `Restful Booker Environment.postman_environment.json` — Postman environment variables

## Environment Variables

| Variable | Description |
|---|---|
| `baseUrl` | Base URL of the Restful Booker API |
| `token` | Authentication token generated during test execution |
| `bookingId` | Booking ID generated after creating a booking |

Only `baseUrl` needs to be set manually.  
`token` and `bookingId` are saved automatically by Postman test scripts.

## How to Run

1. Open Postman.
2. Import the collection file.
3. Import the environment file.
4. Select `Restful Booker Environment`.
5. Open the Collection Runner.
6. Run the requests in sequence.

Recommended order:

1. Create Authentication Token
2. Create Booking
3. Booking Details
4. Update Booking
5. Delete Booking

## Scenarios Tested

- Successful authentication token generation
- Successful booking creation
- Retrieve booking details by ID
- Update existing booking
- Delete existing booking
- Invalid authentication request body
- Invalid password
- Missing `totalprice`
- `totalprice` as `null`
- Negative `totalprice`
- Invalid date logic
- Invalid data type for `totalprice`
- Empty string for `depositpaid`
- Special characters in `additionalneeds`

## Project Status

Completed as a beginner-friendly API testing practice project using Postman, environment variables, and basic automated assertions.
