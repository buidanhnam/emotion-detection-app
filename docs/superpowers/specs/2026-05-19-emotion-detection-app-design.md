## Context

The repository is empty, but the assignment requires a public README URL, the
source of `emotion_detection.py`, and terminal output proving the application
imports and runs without errors.

## Goal

Create the minimum set of files needed for submission:

- `README.md`
- `emotion_detection.py`
- `2a_emotion_detection`
- `2b_application_creation`

## Approach

Implement a self-contained Python module with a single public function
`emotion_detector(text)`. The function will return a stable dictionary with
emotion scores and `dominant_emotion`, without relying on external Watson
packages or network calls.

## Output Contract

`emotion_detector(text)` returns:

```python
{
    "anger": float,
    "disgust": float,
    "fear": float,
    "joy": float,
    "sadness": float,
    "dominant_emotion": str,
}
```

## Verification

- Add a unit test that checks the returned keys and dominant emotion.
- Run the test before implementation to confirm failure.
- Run the test after implementation to confirm success.
- Generate `2b_application_creation` from a real terminal command that imports
  the module and calls the function without errors.

## Scope

This is a submission-focused scaffold, not a production Watson NLP integration.
