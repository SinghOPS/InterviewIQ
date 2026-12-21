# Interview-IQ

**A hackathon-built interview practice prototype with AI feedback and time-aligned emotion insights.**

Interview-IQ displays a recorded interview response and provides a structured evaluation of the candidate's answer. The React frontend sends the response to a backend API, which returns an overall rating, strengths, weaknesses, improvement suggestions, a stronger answer, and emotion labels associated with timestamps in the video.

## Features

- Fixed behavioral interview question with an S3-hosted sample response video
- Timestamp-based emotion display as the video plays
- AI-generated answer rating and written feedback
- Strengths and weaknesses breakdown
- Improvement suggestions and a stronger sample response
- Responsive React interface built as a hackathon prototype

## Tech Stack

- React 18
- Create React App
- Axios
- ReactPlayer
- JavaScript and CSS

The repository contains the frontend. The original hackathon backend was deployed as a cloud-native service using AWS-managed infrastructure; interview analysis and emotion detection require an equivalent API or the original backend deployment.

## How It Works

1. The app presents a behavioral interview question and plays the sample video.
2. The frontend sends the candidate's answer text to `POST /api/interview`.
3. The backend returns:
   - A text response containing structured interview feedback
   - Emotion data containing start/end timestamps and top emotion labels
4. The UI parses the feedback and shows stronger-answer guidance, a rating, and weaknesses or strengths.
5. As the video progresses, the UI matches the current playback time to emotion intervals and displays the active labels.

## Running the Frontend

### Prerequisites

- Node.js
- npm
- A backend serving the API routes described below

### Start locally

```bash
npm install
npm start
```

Open `http://localhost:3000`.

Create React App proxies API requests to `http://127.0.0.1:5000`, as configured in `package.json`.

### Production build

```bash
npm run build
```

The optimized build is written to `build/`.

## API Contract

### Interview analysis

```http
POST /api/interview
Content-Type: application/json

{
  "message": "Candidate interview response"
}
```

The backend should return:

```json
{
  "response": "{\"rating\":85,\"strengths\":[\"...\"],\"weaknesses\":[\"...\"],\"suggestions_for_improvement\":[\"...\"],\"stronger_response\":\"...\"}",
  "emotions": [
    {
      "BeginTime": 0,
      "EndTime": 5,
      "Top_3_Labels": ["confidence", "calm", "focus"]
    }
  ]
}
```

`response` is a JSON-encoded string and is parsed by `src/Interviewer.js`.

The emotion intervals use seconds from the start of the video:

- `BeginTime`: interval start
- `EndTime`: interval end
- `Top_3_Labels`: emotion labels to display during that interval

### Chat prototype

`src/Chat.js` also contains an optional chat endpoint prototype:

```http
POST /api/chat
Content-Type: application/json

{
  "message": "User message"
}
```

It expects a `{ "response": "..." }` response.

## Project Structure

```text
public/             Static CRA assets
src/
  App.js            Application shell
  Header.js         Brand and profile header
  Interviewer.js    Interview video, emotion, and feedback UI
  Chat.js           Standalone chat API prototype
  *.css             Component styles
package.json        Frontend dependencies and API proxy
```

## Hackathon Prototype Status

This project was built quickly to demonstrate the interview-feedback experience. Several areas are intentionally still prototype-level:

- The displayed question and video are currently fixed
- The profile and navigation controls are static
- The New and Try Again buttons are not implemented
- The answer text is initialized with a placeholder rather than captured from the sample video
- The cloud-native backend was built with AWS services but was never packaged as infrastructure-as-code
- The backend source, model prompts, AWS resource configuration, and emotion-processing pipeline are not included in this repository
- The current test suite contains the default Create React App placeholder test

## Testing

```bash
npm test
```
