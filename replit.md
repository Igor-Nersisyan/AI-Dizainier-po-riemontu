# Overview

This AI-powered interior design assistant, built with Streamlit, helps users analyze and reimagine their living spaces. It leverages Google Gemini 2.5 Pro (via OpenRouter) for room analysis and Google Gemini 2.5 Flash Image (via OpenRouter) for generating photorealistic design visualizations using image-to-image generation. The application provides professional design feedback, generates design variants, allows side-by-side comparison, offers material shopping lists, estimates renovation costs, and enables saving, loading, and exporting design packages as PDF reports.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Framework
The application uses Streamlit, chosen for rapid prototyping and built-in state management via `st.session_state`. A wide layout (`layout="wide"`) is used for side-by-side image comparison.

## AI Processing Pipeline
The application uses Google Gemini models via OpenRouter for all AI operations:
1.  **Analysis Stage** (`google/gemini-2.5-pro` via OpenRouter): Analyzes uploaded room images and user input to provide structured design analysis. It processes both image data and text, returning a JSON-formatted analysis.
2.  **Prompt Generation Stage** (`google/gemini-2.5-pro` via OpenRouter): Creates detailed prompts for image generation based on room analysis, user style preferences, and design requirements.
3.  **Image Generation Stage** (`google/gemini-2.5-flash-image` via OpenRouter): Uses image-to-image generation to transform the uploaded room photo based on design prompts. The request uses OpenRouter's `/api/v1/chat/completions` endpoint with `modalities: ["image", "text"]`. Generated images are returned as base64-encoded data URLs for display.
4.  **Refinement Stage** (`google/gemini-2.5-pro` via OpenRouter): Analyzes generated designs and creates improved prompts based on user feedback.
5.  **Recommendations Stage** (`google/gemini-2.5-pro` via OpenRouter): Generates detailed material recommendations and shopping lists based on the final design.

## State Management
`st.session_state` is used for managing application state, storing analysis results, and maintaining data across user interactions to prevent redundant API calls.

## Module Organization
The codebase is organized into focused modules:
-   **app.py**: Main UI, user interactions, and workflow orchestration.
-   **prompts.py**: Stores system prompts as constants.
-   **utils.py**: Contains reusable API wrapper functions.
-   **database.py**: Handles database models and session management with SQLAlchemy.
-   **pdf_generator.py**: Manages PDF report generation.

## Image Processing
Images are converted to base64 encoding for API compatibility. The application supports PIL-compatible image formats.

## Error Handling
API calls are wrapped in try-except blocks, with error messages propagated to the UI.

## Database Architecture
PostgreSQL is used for project persistence, with tables for `projects` (project metadata, analysis, images, `user_id`), `design_variants` (generated images, prompts), and `recommendations` (material recommendations, shopping lists). This supports saving/loading projects, comparing iterations, and project history.

## UI/UX Decisions
-   **Auto-load and Auto-save**: Projects load automatically upon selection and save automatically after key actions (analysis, generation, refinements, recommendations).
-   **Prompt Editing**: Users can edit image generation prompts inline within the design variants section.
-   **No Preset Styles**: Style selection starts empty, allowing users to choose their own preferences without defaults.
-   **Localization**: The application is localized to Russian, including UI elements and PDF content.
-   **Refinement UI**: Refinement options are displayed inline next to each design variant for improved usability.
-   **PDF Export**: Optimized for performance with a two-step generation and caching process, including Cyrillic font support and Markdown processing.
-   **Multi-User Support**: Simple username-based authentication (`user_id`) ensures project data isolation.

# External Dependencies

## Google Cloud Platform
-   **Google Gemini 2.5 Pro**: Used for multimodal image analysis and refining design prompts.
-   **Google Gemini 2.5 Flash Image**: Image-to-image generation model that transforms uploaded room photos based on design prompts while preserving structural geometry.

## Python Libraries
-   **streamlit**: Web application framework.
-   **google-genai**: Google Gemini API client (unified API for all AI operations).
-   **Pillow**: Image manipulation.
-   **python-dotenv**: Environment variable management.
-   **sqlalchemy**: Database ORM.
-   **psycopg2-binary**: PostgreSQL adapter.
-   **reportlab**: PDF generation.
-   **httpx**: HTTP client.

## Environment Configuration
API authentication and database connection strings are managed via environment variables:
-   **OPENROUTER_API_KEY_UII**: OpenRouter API key for all AI operations (analysis, prompt generation, image generation, refinement, recommendations).
-   **DATABASE_URL**: PostgreSQL connection string for project persistence.

# Recent Changes

## May 2026 - Migration to OpenRouter
Migrated all AI calls from direct Google Gemini API to OpenRouter:
- **OpenRouter as unified gateway**: All AI calls now go through `https://openrouter.ai/api/v1`
- **Same models, new routing**: Same Google Gemini models, now called via OpenRouter:
  - Room validation: `google/gemini-2.0-flash`
  - Room analysis: `google/gemini-2.5-pro`
  - Prompt generation: `google/gemini-2.5-pro`
  - Image generation (image-to-image): `google/gemini-2.5-flash-image`
  - Design refinement: `google/gemini-2.5-pro`
  - Recommendations & shopping lists: `google/gemini-2.5-pro`
- **OpenAI SDK for text calls**: Uses `openai` library with `base_url="https://openrouter.ai/api/v1"`
- **Image generation via requests**: Uses `requests.post` to OpenRouter `/chat/completions` with `modalities: ["image","text"]`; images returned in `choices[0].message.images[]`
- **New env var**: `OPENROUTER_API_KEY_UII` replaces `GEMINI_API_KEY`
- **Removed google-genai dependency**: `utils.py` no longer imports `google.genai`