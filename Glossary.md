This page defines common terminology for OpenCue.

## Allocation

A group for organizing render machines by associating them with a *facility* and
a *tag*.

## Cores

The processing units that make up a render machine.

## Cue

A nickname for the entire queuing system, which also prefixes the names of
OpenCue rendering tools, such as *CueGUI* and *Cuebot*.

## CueAdmin

CueAdmin is the OpenCue command-line client. You run this client to administer
an OpenCue deployment. It's written in Python and provides a thin layer over the
OpenCue Python API, *PyCue*.

## Cuebot

Cuebot is a utility that runs in the background on a workstation or server
cluster and performs a variety of important OpenCue management tasks.

## CueSubmit

CueSubmit is a graphical user interface for configuring and launching rendering
jobs to an OpenCue deployment.

## CueGUI

A graphical user interface you run to monitor and manage *jobs*, *layers*, and
*frames*.

## Dependent job

A *job* which won't run until the frames of another job are completed.

## Facility

The location where render machines exist and where *jobs* should run.

## Frames

An individual command that's contained in a *layer*.

## Hard dependency

A frame-to-frame dependency, where only the corresponding *frames* need to
finish.

## Job

A job is a collection of *layers*, which is sent as a *script* to the queue to
be processed on remote *cores*.

## Layers

The sub-jobs in an *outline script* job. Each layer contains a frame range and a
command to execute.

## Outline script

A powerful tool for submitting *jobs* to the *queue*. You can can define an
outline script to batch multiple job submissions into a single job, setting up
dependencies and / or running in parallel. Outline scripts can submit almost any
type of job to the cue, including Maya, Katana, or even shell commands.

## PyCue

PyCue is the OpenCue Python API. OpenCue client-side Python tools, such as
*CueGUI* and *CueAdmin*, all use PyCue for communicating with your OpenCue
deployment.

## PyOutline

PyOutline is a Python library. It provides a Python interface to the job
specification XML, allowing you to construct complex jobs with Python code
instead of working directly with XML. *CueSubmit* uses PyOutline to construct
its job submissions.

## Queue

A queue is a render farm that processes a large number of render *jobs*
according to defined priorities.

## RQD

RQD is a client daemon that runs on all hosts that are doing work for an OpenCue
deployment.

## Service

A collection of resource requirements and tags that can be associated with a
*layer*.

## Soft dependency

When all the *frames* of the first *job* need to finish before the second job
can begin.

## Subscription

A mechanism for associating a show with *allocations* available to that show.

## Tag

A string that can be assigned to a render machine and a *layer*. Frames
contained in a layer with a tag will only render on a render machine that also
shares that tag.

--------------------------------------------------------------------------------

Copyright &copy; 2019 The OpenCue Project Authors | Documentation Distributed
under CC BY 4.0
