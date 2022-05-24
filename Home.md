# Dimrill, a policy based authorisation system

## What the heck is Dimrill ?

Dimrill is a policy based authorization module for JS backends, in short it is designed to decide wether or not a certain user has the rights to access ressources or to perfom action in an Authorization flow.
It is meant to be added after the authentification of the request has taken place, (after you checked for a valid JWT for example).

By being policy based rather than role based, Dimrill offers a much finer granular and custom control over authorization, what's more it doesn't enforce a way to apply policies, giving you complete freedom.