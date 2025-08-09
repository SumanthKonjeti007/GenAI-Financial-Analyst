## GenAI Financial Analyst

A lightweight personal financial analysis service. It ingests market data (stocks and crypto), stores raw data in MongoDB, converts it into vector embeddings in PostgreSQL with PGVector, and uses an LLM (OpenAI or local models via Ollama) to answer questions using Retrieval-Augmented Generation (RAG).

### What it does
- **Data ingestion**: Pulls stock and crypto data using a pluggable client.
- **Storage**: Saves raw data in MongoDB and embeddings in PostgreSQL (PGVector).
- **RAG chat**: Retrieves relevant context and asks an LLM to generate answers.
- **Model flexibility**: Works with OpenAI (e.g., GPT-4 class) or local models (e.g., DeepSeek, Mistral, Gemma) via Ollama.
- **Security (optional)**: Can be protected with Keycloak.

### Prerequisites
- **Java 22**
- **Docker** and **Docker Compose**
- **MongoDB** and **PostgreSQL with PGVector** (local via Docker compose provided below)
- API keys as needed:
  - **Market data API key** (e.g., Alpha)
  - **OpenAI API key** if using OpenAI models (optional)
  - **Keycloak** set up if enabling security (optional)

### Quick start
1. Configure application properties for your environment:
   - `spring.data.mongodb.uri`
   - `spring.datasource.url` (PostgreSQL with PGVector)
   - `alpha.api-key`
   - One of:
     - `spring.ai.openai.api-key` (for OpenAI), or
     - `spring.ai.ollama.base-url` (for Ollama/local models)

2. Start local databases:
   ```bash
   docker-compose up -d
   ```

3. Build:
   ```bash
   mvn clean install
   ```

4. Run:
   ```bash
   mvn spring-boot:run
   ```

### API
- **POST `/load`**: Loads/refreshes market data into MongoDB and embeddings into PGVector.
- **POST `/chat/question`**: Body `{ "question": "..." }` to ask a question. Uses RAG over your indexed data.

If security is enabled, include a Bearer token in requests.

### Example requests
- (Optional) Get a token via Keycloak:
  ```bash
  curl --location 'http://localhost:8080/realms/<realm>/protocol/openid-connect/token' \
    --header 'Content-Type: application/x-www-form-urlencoded' \
    --data-urlencode 'grant_type=password' \
    --data-urlencode 'client_id=<client_id>' \
    --data-urlencode 'username=<username>' \
    --data-urlencode 'password=<password>'
  ```

- Load data (requires token if security is enabled):
  ```bash
  curl --location 'http://localhost:9090/load' \
    --header 'Authorization: Bearer <TOKEN>'
  ```

- Ask a question (requires token if security is enabled):
  ```bash
  curl --location 'http://localhost:9090/chat/question' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer <TOKEN>' \
    --data '{
      "question": "Which large-cap tech stocks had the highest 30-day volatility?"
    }'
  ```

### Configuration notes
- Ensure PostgreSQL has the PGVector extension enabled.
- Choose one model provider at a time (OpenAI or Ollama) unless you explicitly support multiple.
- The `/load` endpoint can be run on a schedule or manually as needed.

### Roadmap (short)
- Add benchmarking across reasoning vs. general models
- Improve RAG retrieval and prompt robustness to reduce hallucinations
- Explore serverless deployment options and cost/perf trade-offs

### Disclaimer
This project is for educational and experimental use only and does not provide financial advice.


