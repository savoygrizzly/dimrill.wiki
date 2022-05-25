# Dimrill, a policy based authorisation system

## Getting Started

Dimrill is a policy based authorization module for your NodeJS app's backend, in short it is designed to decide wether or not a certain user has the rights to access ressources or to perfom action in an Authorization flow.
It is meant to be added after the authentification of the request has taken place, (after you checked for a valid JWT for example).

By being policy based rather than role based, Dimrill offers a much finer granular and custom control over authorization, what's more it doesn't enforce a way to apply policies, giving you complete freedom.

## Quickstart

First of all, add Dimrill to your prject using your favorite package manager.

`yarn add dimrill`

or

`npm install dimrill`

We will use a simple expressJS example even though Dimrill isn't specifically as an express middleware, so you can use it with the framework or even deployment method of your choice.
