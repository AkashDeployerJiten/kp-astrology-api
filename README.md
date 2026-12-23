# Jini Rashi Engine — KP Astrology API

High-precision **KP (Krishnamurti Paddhati) & Vedic Astrology API** running on Cloudflare's global edge network using `astronomy-engine`.

**[Try Free on RapidAPI (1,000 req/month)](https://rapidapi.com/jinirashiengine/api/jini-rashi-engine)**

## Features
- **KP New Ayanamsha & Mean Node** support
- **Planetary Longitudes**, retrograde status & speed
- **Rashi, Nakshatra, Pada**, Star Lord, Sub Lord & Sub-Sub Lord
- **12 Placidus House Cusps**
- **Complete House & Planet Significators** (A, B, C, D)
- **Ruling Planets (RP)** with Rahu/Ketu agents

## Quick Start (`cURL`)

```bash
curl --request POST \
  --url https://jini-rashi-engine.p.rapidapi.com/api/v1/kp/calculate \
  --header 'Content-Type: application/json' \
  --header 'x-rapidapi-host: jini-rashi-engine.p.rapidapi.com' \
  --header 'x-rapidapi-key: YOUR_RAPIDAPI_KEY' \
  --data '{"timestampUtc":"1990-01-01T12:00:00Z","lat":28.6139,"lon":77.209}'
