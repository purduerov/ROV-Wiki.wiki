## Table of contents
* [Introduction](#introduction)
* [Framework](#framework)
    * [Data Flow](#data-flow)
* [Creating a Telemetry Component](#creating-a-telemetry-component)
* [Creating a Control Component](#creating-a-control-component)
* [Troubleshooting](#troubleshooting)

## Introduction
The Pilot Interface aims to combine all control and telemetry functions into one software package though that is just the aim. In reality, it's thrown together to work with enough effort, but it does cut down on a lot of work in some aspects.

## Framework
The interface is built on Electron.js, so you will need Node.js installed to run it. It also requires whatever machine is running to have ROS installed as well. So, provided that both Node.js and ROS are installed on the machine, here are the steps to get the software running out of the box:


0. Have ROV up and running and your computer connected to the same network.
    * Also have the gamepad connected
1. Navigate to the `surface` subfolder of the X-- repo.
2. `npm install`
3. `npm run build`
4. `npm start`

You should now be able to control the ROV.

#### Structure
* Backend
    * ROS - Communication/Control with ROV
    * Electron.js - Communication with ROS and frontend
* Frontend
    * React.js - Display and control components

### Data Flow


## Creating a Telemetry Component

## Creating a Control Component

## Troubleshooting