TBD

# General
The referee box (refbox) is the software component of the RCLL competition tasked with automatic evaluation, monitoring, and control of the game. As such, it provides communication interfaces for referee-side frontends and for the robots of the participating teams. Because of their different usage scenarios, different methods of communication are used.

For referee-side frontends, typically a stable connection between the actual refbox and a frontend-client is assumed. Functionality provided by these interfaces allow full control of an appropriately configured refbox. These include setting the teams, switching phases, manually adding points and conforming deliveries.

For robots, the refbox is the single point of communication outside of team-internal communication. It provides all essential game information (i.e. ground truths for machine positions, game time, game phase, orders, machine configurations) and is the single point of instruction for all the machines on the field. Additionally, robots need to transmit beacon signals periodically to the refbox. Because of potentially unstable wifi setups in competition environments, a stable connection can not be assumed for robot <-> refbox communication. 

Two different protocols are provided for refbox interaction. A Google protocol buffers based protocol can be for both communication scenarios (frontends and robots), but is phased out for frontends. A simple web socket based protocol using JSON for data formatting can be used to implement frontend applications. 

# Protocol Buffers 
Protocol Buffers (protobuf) are a data format used for serialisation of structured data. The formats are extensible and provide for basic data types, nesting, structure re-use, efficient serialization and deserialization, and variable-length lists. Compilers to create code for common languages like C++, Java, or Python to access the data are provided. The protobuf definitions for all messages that can used for communication with the refbox come with this repository. 

## Framing Protocol

## Refbox

## Robots

## Clients

# Websockets