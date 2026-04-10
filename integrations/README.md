# Integration Reference

**Complete integration catalog for 60+ platforms, APIs, protocols, and services connected through the lifestyle automation platform.**

---

**Built by Tanveer Hussain**

- [Upwork Profile](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)
- [LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/)
- [GitHub](https://github.com/tannu64)

---

## Overview

Every module in this platform relies on robust integrations with external services. This document catalogs every connected platform, its authentication method, data exchange format, rate limits, and the automation capabilities it enables. The integration middleware normalizes data from disparate sources into a unified event bus, allowing any trigger from any platform to drive actions on any other platform.

---

## Integration Middleware Architecture

```
+---------------------------------------------------------------+
|                   INTEGRATION MIDDLEWARE                         |
+---------------------------------------------------------------+
|                                                                 |
|  INBOUND                EVENT BUS              OUTBOUND         |
|  =======                =========              ========         |
|                                                                 |
|  [REST API]-------+                       +--->[REST API]      |
|  [Webhooks]-------+    +-------------+    |   [Webhooks]       |
|  [MQTT]----------++--->| Event       |----+--->[MQTT Pub]      |
|  [WebSocket]-----+    | Router &    |    |   [Push Notif]     |
|  [GraphQL]-------+    | Transform   |    +--->[Email]          |
|  [Zigbee/Z-Wave]-+    +-------------+    |   [SMS]            |
|  [BLE]------------+         |            +--->[Slack]          |
|                             v                 [Telegram]       |
|                     +-------------+                             |
|                     | State Store |                             |
|                     | & Cache     |                             |
|                     +-------------+                             |
|                                                                 |
+---------------------------------------------------------------+
```

---

## Smart Home Integrations

| Platform | Auth Method | API Type | Rate Limit | Key Operations |
|----------|-----------|----------|-----------|----------------|
| Home Assistant | Long-lived token | REST + WebSocket | Unlimited (local) | Entity control, automation trigger, state read |
| Google Nest (SDM) | OAuth 2.0 | REST API | 10 req/min | Thermostat, camera, doorbell |
| Apple HomeKit | HAP pairing | HomeKit ADK | Real-time events | All accessory types |
| Philips Hue | Bridge API key | REST API (local) | 10 req/s per resource | Lights, groups, scenes, sensors |
| IKEA DIRIGERA | OAuth 2.0 | REST API | TBD | Lights, blinds, sensors, speakers |
| SmartThings | OAuth 2.0 / PAT | REST API | 250 req/day (free) | Devices, scenes, automations |
| Govee | API key | REST API | 100 req/min | Lights, appliances, H6xxx series |
| LIFX | OAuth 2.0 / token | REST API | 120 req/min | Lights, scenes, effects |
| ecobee | OAuth 2.0 | REST API | Varies | Thermostat, sensors, schedules |
| Dyson | Account auth | MQTT (local) | N/A | Fans, purifiers, heaters |

---

## Health & Fitness Integrations

| Platform | Auth Method | API Type | Sync Frequency | Key Data |
|----------|-----------|----------|----------------|----------|
| Fitbit | OAuth 2.0 | REST API | 150 req/hr | Steps, HR, sleep, SpO2, food, weight |
| Garmin Connect | OAuth 1.0a | REST API | Varies | Activities, body battery, stress, HRV |
| Apple Health | HealthKit entitlement | Framework API | Real-time | 80+ data types |
| Oura Ring | OAuth 2.0 | REST API v2 | Hourly | Sleep, readiness, activity, temperature |
| WHOOP | OAuth 2.0 | REST API | 15 min | Strain, recovery, sleep, HRV |
| Strava | OAuth 2.0 | REST + Webhooks | Real-time on activity | Activities, segments, routes, HR zones |
| MyFitnessPal | OAuth 2.0 | REST API | On-demand | Food diary, nutrients, goals |
| Peloton | Session auth | REST API | After each class | Workouts, output, HR, cadence |
| Cronometer | API key | REST API | On-demand | Detailed micronutrient tracking |

---

## E-commerce & Shopping Integrations

| Platform | Auth Method | API Type | Rate Limit | Key Operations |
|----------|-----------|----------|-----------|----------------|
| Shopify | OAuth 2.0 / API key | REST + GraphQL | 40 req/s (Plus) | Products, orders, customers, inventory |
| Amazon SP-API | OAuth 2.0 + AWS Sig | REST API | Varies by endpoint | Orders, inventory, pricing, reports |
| WooCommerce | API keys | REST API v3 | Server-dependent | Products, orders, coupons, customers |
| Stripe | API key | REST API | 100 req/s | Payments, subscriptions, invoices |
| PayPal | OAuth 2.0 | REST API v2 | Varies | Payments, invoicing, mass payouts |
| Instacart | Partner API | REST API | Rate-limited | Product search, cart, delivery scheduling |
| Kroger | OAuth 2.0 | REST API | Rate-limited | Products, cart, locations, coupons |
| eBay | OAuth 2.0 | REST API | 5,000 req/day | Listings, orders, inventory |

---

## Transportation & Travel Integrations

| Platform | Auth Method | API Type | Rate Limit | Key Data |
|----------|-----------|----------|-----------|----------|
| Google Maps Platform | API key | REST API | Varies by service | Directions, places, geocoding, traffic |
| FlightAware (AeroAPI) | API key | REST API | Tiered | Flight tracking, delays, positions |
| Deutsche Bahn | API key | REST API v6 | Rate-limited | Schedules, delays, stations, connections |
| TfL London | App key | REST API | 500 req/min | Arrivals, disruptions, journey plans |
| Uber | OAuth 2.0 | REST API | Rate-limited | Ride estimates, requests, receipts |
| Lyft | OAuth 2.0 | REST API | Rate-limited | Ride estimates, requests, history |
| ChargePoint | API key | REST API | Rate-limited | Station availability, pricing, sessions |
| Tesla | OAuth 2.0 | REST API | Rate-limited | Vehicle data, charging, climate |

---

## Personal Development Integrations

| Platform | Auth Method | API Type | Key Data |
|----------|-----------|----------|----------|
| Duolingo | Session auth | REST API | XP, streak, lessons, league |
| Habitica | API key + user ID | REST API | Habits, dailies, to-dos, rewards |
| Headspace | OAuth 2.0 | REST API | Sessions, streak, pack progress |
| Notion | OAuth 2.0 | REST API | Pages, databases, blocks |
| Todoist | OAuth 2.0 | REST + Sync API | Tasks, projects, labels, filters |

---

## Notification & Communication Integrations

| Channel | Auth Method | API Type | Use Cases |
|---------|-----------|----------|-----------|
| Apple Push (APNs) | Certificate / token | HTTP/2 | iOS/macOS native notifications |
| Pushover | API token + user key | REST API | Cross-platform push with priority levels |
| Telegram Bot | Bot token | REST API | Rich notifications with buttons/images |
| Slack | OAuth 2.0 / webhook | REST + Events API | Team notifications, home status channels |
| Email (SMTP) | App password | SMTP | Daily digests, reports, alerts |
| SMS (Twilio) | Account SID + token | REST API | Critical alerts, two-factor |
| Discord | Bot token / webhook | REST + Gateway | Community notifications |

---

## Automation Middleware Platforms

| Platform | Role in System | Integration Method |
|----------|---------------|-------------------|
| Node-RED | Visual flow programming, protocol bridging | HTTP nodes, MQTT, WebSocket |
| n8n | Complex multi-step workflow automation | Webhooks, API nodes, credentials |
| IFTTT | Simple trigger-action automations | Applets, webhooks |
| Zapier | Business process automation | Zaps, webhooks, API connectors |
| Make (Integromat) | Advanced data transformation workflows | Scenarios, webhooks, HTTP modules |

---

## Authentication Methods Summary

```
  OAuth 2.0                API Keys              Custom Auth
  =========                ========              ===========

  - Fitbit                 - Philips Hue         - Dyson (MQTT)
  - Garmin                 - Home Assistant       - Peloton (session)
  - Strava                 - FlightAware         - Duolingo (session)
  - Shopify                - Google Maps          - Ring (2FA flow)
  - Stripe                 - Deutsche Bahn
  - Uber/Lyft              - Pushover
  - Google Nest            - Telegram
  - Apple (various)        - Govee
  - WHOOP                  - LIFX
  - Oura Ring              - n8n
```

---

## Keywords

`API integration platform` `OAuth 2.0 authentication` `REST API automation` `webhook integration` `MQTT IoT protocol` `Zigbee Z-Wave bridge` `Home Assistant API` `Shopify API integration` `Fitbit API` `Garmin Connect API` `Google Maps API` `Stripe API` `webhook automation` `Node-RED integration` `n8n workflow automation` `multi-platform data sync` `real-time event processing` `API rate limit management` `smart home protocol bridge` `integration middleware`
