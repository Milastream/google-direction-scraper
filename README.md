[Google Direction Scraper](https://apify.com/dev_bodex/google-direction-scraper?fpr=data)

This Apify actor scrapes detailed directions from Google Maps, providing route information such as distance, travel time, and step-by-step instructions for various modes of transportation (driving, walking, cycling, public transport, etc.). This is useful for generating route data for apps, transportation analysis, or travel planning.

# Features

- **Input**: Provide starting and destination locations (either as addresses or coordinates).
- **Modes of Transport**: Supports multiple modes of transportation:
**Driving**,
**Walking**,
**Cycling**,
**Flight**,
**Transit**,
**Two Wheeler**,
- **Detailed Route Information**: Retrieves essential route details:
**Total distance**,
**Estimated travel time**,
**Step-by-step directions (turn-by-turn)**,
**Transportation mode (e.g., driving, walking, cycling)**,
**Estimated arrival time for public transportation**,
**Directions with Google Maps link**,
- **Output Formats**: Results are available in JSON format for easy integration and further use.

# How It Works

This actor queries Google Maps for directions between the specified origin and destination locations and parses the results to extract key details about the route, travel time, distance, and steps.

# Input

The input is a JSON object that includes the following fields:

```
{
  "source": "New York",
  "destination": "Washington"
}
```

- **source**: The starting location for the route (can be an address or coordinates).
- **destination**: The destination location for the route (can be an address or coordinates).

# Output

The output is a JSON object containing detailed route information for the trip. Here’s an example of what the output might look like:

```
[{
  "source": "New York",
  "destination": "Washington",
  "mode": {
    "best": [
      {
        "mode": "Driving",
        "duration": "43 hr",
        "metre": "2,919 miles",
        "direction": "via I-80 W",
        "means": null,
        "info": "43 hr without traffic\n This route has tolls.\n Your destination is in a different time zone."
      },
      {
        "mode": "Driving",
        "duration": "43 hr",
        "metre": "2,923 miles",
        "direction": "via I-40 W",
        "means": null,
        "info": "43 hr without traffic"
      },
      {
        "mode": "Flights",
        "duration": "7 hr 35 min",
        "metre": null,
        "direction": "New York, NY—Fresno, CA",
        "means": null,
        "info": null
      }
    ],
    "walk": [
      {
        "mode": "Walking",
        "duration": "1,033 hr",
        "metre": "2,830 miles",
        "direction": "via IA-2 E",
        "means": null,
        "info": " This route includes a ferry.\n This route has restricted usage or private roads.\n Your destination is in a different time zone."
      }
    ],
    "driving": [
      {
        "mode": "Driving",
        "duration": "43 hr",
        "metre": "2,919 miles",
        "direction": "via I-80 W",
        "means": null,
        "info": "43 hr without traffic\n This route has tolls.\n Your destination is in a different time zone."
      },
      {
        "mode": "Driving",
        "duration": "43 hr",
        "metre": "2,923 miles",
        "direction": "via I-40 W",
        "means": null,
        "info": "43 hr without traffic"
      },
      {
        "mode": "Driving",
        "duration": "43 hr",
        "metre": "2,954 miles",
        "direction": "via I-70 W",
        "means": null,
        "info": "43 hr without traffic"
      }
    ],
    "two-wheeler": null,
    "transit": null,
    "flight": [
      {
        "mode": "Flights",
        "duration": "7 hr 35 min+ - from $481",
        "metre": null,
        "direction": "New York, NY—Fresno, CA",
        "means": null,
        "info": null
      }
    ],
    "cycling": [
      {
        "mode": "Cycling",
        "duration": "296 hr",
        "metre": "3,533 miles",
        "direction": "via Empire State Trl",
        "means": null,
        "info": " This route includes a ferry.\n This route crosses through Canada.\n This route has restricted usage or private roads.\n Your destination is in a different time zone."
      }
    ]
  }
}]
```

# Key Scraped Data

- **Source:** Starting location.
- **Destination:** Final destination.
- **Distance:** Total distance of the route.
- **Duration: Estimated travel time.
- **Mode of Transport:** Driving, walking, cycling, or transit.
- **Steps:** Turn-by-turn directions for each leg of the journey.

# Output Formats

JSON

# Usage

#On the Apify Platform

1. Go to the Google Direction Scraper actor on Apify.
2. Click Try for Free.
3. Provide the origin, destination, and mode of transport.
4. Run the actor and wait for it to complete.
5. Download the results in your preferred format (JSON).

# Locally via Apify CLI

1. Install Apify CLI.
2. Run the actor locally using the following command:

```
apify run your-username/google-direction-scraper --input='{"source": "New York", "destination": "Washington"}'
```

# Input Example

```
{
  "source": "New York",
  "destination": "Washington"
}
```

This input will fetch the directions from New York to Washington.

# Use Cases

- **Travel and Route Planning:** Get detailed directions between locations for driving, walking, or public transport.
- **Logistics and Transportation:** Automate route generation for delivery services, ridesharing, or commuting apps.
- **Research and Analysis:** Extract travel time and distance data for city planning, transportation studies, or efficiency improvements.

# Limitations

1. Only fetches directions available via Google Maps.
2. Public transportation data may vary based on the region and time of day.