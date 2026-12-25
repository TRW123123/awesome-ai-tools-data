## Overview

MartLLM is a hosted API marketplace: one endpoint and one key reach 1,443 chat, image, video, speech and music models, and each call is routed to a third-party provider and billed at that provider's price from a prepaid balance. Requests use the OpenAI or Anthropic wire formats, so an existing client works by changing the base URL, and per-key spend limits and per-minute rate limits cap what a key can do.

An MCP server exposes the catalog to agents, with a quote tool that prices one exact generation (model, duration, resolution, image count) as a dry run before anything is generated or charged.

## Features

- OpenAI and Anthropic wire formats
- One key for every model in the catalog
- MCP server with model lookup, list and quote tools, plus a keyless public read-only layer
- Quote an exact request before it runs
- Per-key spend limits and per-minute rate limits
- Prepaid balance billing

## Pricing Model

Prepaid balance billing, per call, from a $5 top-up. No free tier; a failed request costs nothing.

## Licensing

Proprietary

## Official Website

https://martllm.com/docs/quickstart
