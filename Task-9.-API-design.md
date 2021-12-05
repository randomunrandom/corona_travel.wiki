# API usage

## 2D Map
User opens 2D map to see places that he visited, user selects a place on a map, user is reminded of his past

## 3D Map
Part of a scenario 2: User sees 3D Media of a place, clicks on any point of the area. The map shows the views of the selected place in map.

## Quiz Manager
User accepts the offer to have quiz. The system shows the list of questions for the quiz.

## Fact Searcher
Administrator decides to add new place to the app. He adds place to the database and in order to find facts for new place he requests fact searcher via API. Facts are saved in database with relevant attributes.

# Solution Stack

## Implementation
* API definition: OpenAPI
* Connection server for API: python uvicorn
* App framework: python FastAPI (ASGI)
* Serialization/state format: json

## Testing tools
pytest

## Operations
* App initializer – none
* Code build – No explicit build, project info with pyproject.toml
* CI/CD pipeline – GitHub Actions
* Delivery method – Docker
* Monitoring – Grafana

