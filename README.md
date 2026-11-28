chatgpt 300 api key

sk-1d47689e049f7f25d2663aed2966c8435bc6744788e94640e1f074cb3a24f267



model_provider = "OpenAI"
model = "gpt-6.1-sol"
review_model = "gpt-6.1-sol"
web_search = "live"
disable_response_storage = true
network_access = "enabled"
windows_wsl_setup_acknowledged = true

[model_providers.OpenAI]
name = "OpenAI"
base_url = "https://api.xingchiapi.com/v1"
model_catalog_url = "https://api.xingchiapi.com/v1/models"
wire_api = "responses"
requires_openai_auth = false
experimental_bearer_token = "sk-1d47689e049f7f25d2663aed2966c8435bc6744788e94640e1f074cb3a24f267"
http_headers = { "x-openai-actor-authorization" = "local-image-extension" }

[features]
api_key_model_discovery = true
image_generation = true
goals = true
