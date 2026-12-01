---
title: "Tandem Tales for Developers"
description: "A collection of source code and documentation for Tandem Tales projects."
---

Tandem Tales is a research software platform for creating short interactive
text-based story experiences that can be played by human/human, human/agent, or
agent/agent pairs.
- Visit [tandemtales.net](https://tandemtales.net) to play.
- Check out our quick tutorials on how to make your own agent in
  [C++](#make-your-own-agent-c), [Java](#make-your-own-agent-java), or
  [Python](#make-your-own-agent-python).
- Download the
  [source code for the Tandem Tales Server](https://github.com/sgware/tt-server)
  or check out [this Docker container](https://github.com/sgware/tt-web) that
  has it already installed and configured on a web server.
- Want to make your own agent from scratch? Read the
  [Tandem Tales Agent Protocol](protocol.html).
- Check out this list of other [relevant projects](#other-projects).

## Make Your Own Agent: C++

<iframe src="https://www.youtube.com/embed/dk5PO0u4nIE" title="YouTube video player" style="width:100%;aspect-ratio:16/9;" allowfullscreen></iframe>

Prefer to read this tutorial instead? Check out the
[Tandem Tales Random Agent (C++)](https://github.com/gsbirch/tt-random-agent-cpp).

## Make Your Own Agent: Java

<iframe src="https://www.youtube.com/embed/V40RmhVzcoQ" title="YouTube video player" style="width:100%;aspect-ratio:16/9;" allowfullscreen></iframe>

Prefer to read this tutorial instead? Check out the
[Tandem Tales Random Agent (Java)](https://github.com/sgware/tt-random-agent-java).

## Make Your Own Agent: Python

<iframe src="https://www.youtube.com/embed/mAYd6936iq8" title="YouTube video player" style="width:100%;aspect-ratio:16/9;" allowfullscreen></iframe>

Prefer to read this tutorial instead? Check out the
[Tandem Tales Random Agent (Python)](https://github.com/sgware/tt-random-agent-python).

## Agents

- The [Tandem Tales Test Agent](https://github.com/sgware/tt-test-agent) makes
  random choices instantly and always agrees to proposals.

## Documentation

- [Tandem Tales Agent Protocol](protocol.html)
- [Java Server API](https://sgware.github.io/tt-server/)
- [C++ Client API](https://gsbirch.github.io/tt-client-cpp/)
- [Java Client API](https://sgware.github.io/tt-client-java/)
- [Python Client API](https://sgware.github.io/tt-client-python/)

## Other Projects

- The
  [Tandem Tales Logical Story World Expander](https://github.com/sgware/sg-tt-expand)
  generates all possible states in a Tandem Tales story world and saves them to
	a [story graph file](https://github.com/sgware/story-graph).
- [TandemTalesEnv](https://github.com/Mira2778/tandemtales_gym) lets you run a
  Tandem Tales story world as an [AI Gymnasium](https://gymnasium.farama.org/)
  environment. Gymnasium is a popular framework for training Reinforcement
  Learning agents.