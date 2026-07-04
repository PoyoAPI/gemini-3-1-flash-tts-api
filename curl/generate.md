# Gemini 3.1 Flash TTS cURL Examples

Use these requests to submit a generation task and poll for the result.

## Generate

```bash
export POYO_API_KEY="YOUR_POYO_API_KEY_HERE"
export POYO_BASE_URL="https://api.poyo.ai"

curl --fail-with-body --request POST \
  --url "$POYO_BASE_URL/api/generate/submit" \
  --header "Authorization: Bearer $POYO_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "gemini-3-1-flash-tts",
  "input": {
    "text": "[enthusiasm] Welcome to the product walkthrough. This short narration was generated from a backend API workflow.",
    "style_instructions": "Clear, warm product narration with natural pacing.",
    "voice": "Zephyr",
    "language_code": "en",
    "temperature": 0.7,
    "output_format": "mp3"
  }
}'
```

Store the returned `data.task_id`, then poll:

```bash
curl --fail-with-body --request GET \
  --url "$POYO_BASE_URL/api/generate/status/task-unified-example" \
  --header "Authorization: Bearer $POYO_API_KEY"
```

## Two Speaker Draft

```json
{
  "model": "gemini-3-1-flash-tts",
  "input": {
    "text": "Speaker 1: The first draft is ready. Speaker 2: Great, let us compare it with the product storyboard.",
    "speakers": [
      {
        "speaker_id": "Speaker 1",
        "voice": "Zephyr"
      },
      {
        "speaker_id": "Speaker 2",
        "voice": "Puck"
      }
    ],
    "output_format": "mp3"
  }
}
```

## Expected Submit Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "not_started",
    "created_time": "2026-07-04T08:00:00"
  }
}
```

## Expected Status Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "finished",
    "progress": 100,
    "files": [
      {
        "file_url": "https://storage.poyo.ai/generated/output-file",
        "file_type": "media"
      }
    ],
    "error_message": null
  }
}
```
