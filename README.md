# Mai Project – “Hello My” Wake Word Request

## Overview

**Mai** is an experimental AI companion and English-learning assistant designed primarily for Vietnamese children.

The project is currently being developed on ESP32-S3 based hardware and uses the XiaoZhi / ESP32 ecosystem for voice interaction.

One of the current development priorities is creating a wake word that is natural and easy for Vietnamese children to pronounce.

For this reason, we would like to request support from Espressif for creating a custom wake word model:

**Hello My**

## Why “Hello My”?

“Mai” is a very common female given name in Vietnam.

In Vietnamese pronunciation, the name **Mai** sounds very similar to the English word **My**.

Therefore:

**Hello My**

is naturally understood by Vietnamese users as:

**Hello Mai**

or in Vietnamese:

**Xin chào Mai**

This phrase fits the identity of the project while also using English phonetics that may be easier to work with in an English wake-word recognition model.

The phrase is short, simple, friendly, and suitable for children.

## Current Wake Word

During the prototype stage, the Mai device is currently using:

`wn9__jarvis__tts`

with the wake word:

**Jarvis**

This has been useful for testing the wake-word system and confirming that wake-word detection works correctly on our ESP32-S3 hardware.

However, “Jarvis” is not an ideal wake word for Vietnamese children.

Many Vietnamese children find the English pronunciation of “Jarvis” difficult. In practical testing, they often need to repeat the word several times before the device wakes up.

For a children's product, the wake phrase should be much easier and more natural to pronounce.

## Requested Wake Word

We would like to create a wake word model for:

**Hello My**

Expected pronunciation:

**/həˈloʊ maɪ/**

The intended meaning in the Mai project is:

**Hello Mai**

where **Mai** is the name of the AI companion.

## Target Platform

The current prototype hardware is based on:

* ESP32-S3
* Espressif ESP-SR / WakeNet ecosystem
* XiaoZhi ESP32 firmware
* Vietnamese and English voice interaction

The existing WakeNet model `wn9__jarvis__tts` is already working successfully in our firmware.

Our goal is ideally to replace the current Jarvis wake-word model with a custom **Hello My** model while keeping the rest of the wake-word implementation unchanged as much as possible.

Conceptually:

`wn9__jarvis__tts`

would be replaced by a model recognizing:

`Hello My`

## Development Goal

At this stage, this is a prototype and evaluation project.

We would be very grateful if Espressif could advise us whether it is possible to:

1. Generate an evaluation/test WakeNet model for **“Hello My”**.
2. Provide a model file compatible with the ESP32-S3 / ESP-SR environment.
3. Allow us to test the wake word before considering any commercial/custom wake-word service.
4. Provide guidance on the recommended pronunciation dataset or recording requirements if training samples are required from us.

We are happy to provide additional information about:

* ESP32-S3 hardware
* ESP-IDF version
* ESP-SR version
* firmware configuration
* current WakeNet configuration
* audio samples
* pronunciation samples from Vietnamese speakers

if needed.

## Project Status

Mai is currently in the prototype stage.

The existing ESP32-S3 firmware is operational, including:

* Vietnamese voice interface
* WakeNet wake-word detection
* XiaoZhi voice communication
* AI conversation
* experimental Mai gateway/server architecture

The custom wake word is intended to improve the usability of the device for Vietnamese children before further development.

## Repository Purpose

This repository is primarily intended to document the wake-word requirement and provide a public technical reference when contacting Espressif.

It may later contain:

* pronunciation samples
* test recordings
* wake-word test results
* ESP-SR configuration information
* integration notes

## Requested Phrase

> **Hello My**

Project interpretation:

> **Hello Mai**

Vietnamese interpretation:

> **Xin chào Mai**

Thank you to the Espressif team for developing the ESP32 and ESP-SR ecosystem and for any guidance or support you can provide for this experiment.
