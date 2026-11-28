# JumpIQ

JumpIQ helps high jump athletes connect a video review to their next training session. The dashboard brings together readiness, video feedback, training, nutrition, and a coaching view.

## Use JumpIQ

[Open JumpIQ](https://jumpiq.kaysan-marinez.chatgpt.site/) and pick **Review** to explore a sample jump. The [interactive prototype](https://jumpiq-prototype.kaysan-marinez.chatgpt.site/) also lets you enter a readiness check-in and calculate a training or nutrition plan.

The hosted app uses sample reviews. Live video processing requires the FastAPI backend.

## Implementation

- A Next.js and TypeScript frontend breaks the workflow into a dashboard, video upload and review, training, nutrition, and coaching screens.
- A FastAPI backend models athlete profiles and runs video-analysis logic that identifies phases and produces structured feedback. Tests cover deterministic fallbacks where video-processing dependencies are unavailable.
- An earlier build-free prototype tests the same workflow with sample data and simulated video analysis. It demonstrates how a coach or athlete might navigate from an assessment to a plan.

The project is a prototype. Its feedback and readiness calculations are intended for exploring the workflow.

[Back to the portfolio](../README.md)
