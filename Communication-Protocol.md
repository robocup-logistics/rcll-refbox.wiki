TBD

# General
The referee box (refbox) is the software component of the RCLL competition tasked with automatic evaluation, monitoring, and control of the game. As such, it provides communication interfaces for referee-side frontends and for the robots of the participating teams. Because of their different usage scenarios, different methods of communication are used.

For referee-side frontends, typically a stable connection between the actual refbox and a frontend-client is assumed. Functionality provided by these interfaces allow full control of an appropriately configured refbox. These include setting the teams, switching phases, manually adding points and conforming deliveries.

For robots, the refbox is the single point of communication outside of team-internal communication. It provides all essential game information (i.e. ground truths for machine positions, game time, game phase, orders, machine configurations) and is the single point of instruction for all the machines on the field. Additionally, robots need to transmit beacon signals periodically to the refbox. Because of potentially unstable wifi setups in competition environments, a stable connection can not be assumed for robot <-> refbox communication. 

Two different protocols are provided for refbox interaction. A Google protocol buffers based protocol can be for both communication scenarios (frontends and robots), but is phased out for frontends. A simple web socket based protocol using JSON for data formatting can be used to implement frontend applications. 

# Protocol Buffers 

## Overview

## Framing Protocol

## Robots

## Clients

# Websockets