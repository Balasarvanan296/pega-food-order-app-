# Food Order App — Pega Platform

A case-management based food ordering application built on Pega, covering the full order lifecycle from restaurant registration to order delivery, with three distinct user roles: **customer**, **restaurant owner**, and **admin**.

## Overview

The application models two core business processes as Pega case types:

- **Order Management** — the end-to-end order lifecycle, from placement through restaurant confirmation to delivery tracking.
- **Restaurant Registration** — onboarding new restaurants onto the platform.

## Application structure

The app is organized into three rulesets for clear separation of concerns:

| Ruleset | Purpose |
|---|---|
| `FoodOrderApp` | Core application functionality |
| `FoodOrderAppInt` | External integrations (e.g. payment gateway) |
| `FoodOrderAppTest` | Testing |

Three access groups control who can do what in the system: **restaurant owner**, **customer**, and **admin**.

The work class `FoodOrderApp-Work-Order` handles the creation and processing of food order cases.

## Key Pega rules used

- **Flow rules** — manage the order lifecycle, with stages for order placement, restaurant confirmation, and delivery tracking.
- **Decision Tables** — apply discounts dynamically based on order conditions.
- **Section rules** — build an intuitive, role-specific user interface for customers and restaurant owners.
- **Data Pages** — fetch restaurant menu details on demand.
- **REST Connector** — integrate with a payment gateway for order checkout.

## Challenges and solutions

**Dynamically loading restaurant menus.** Menus needed to change based on which restaurant the customer selected. This was solved by configuring parameterized Data Pages that fetch menu details efficiently based on the selected restaurant.

**Secure payment integration.** The app integrates with a payment gateway through a REST Connector, with error handling built in to ensure reliable transactions.

## What's in this repo

This repo contains the exported Pega application (rules, schema, and DB configuration) as a deployable package. Since Pega applications are built through configuration rather than hand-written source files, the export package is the closest equivalent to source code, and this README documents the design decisions and logic behind it.

## Tech stack

Pega Platform · Case Management · Flow Rules · Decision Tables · Data Pages · REST Integration

---
*Built as part of Pega System Architect / Senior System Architect certification practice.*
