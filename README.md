# Automated-AI-Video-Generation-and-TikTok-Upload

## Description

This project automates the process of generating viral video content optimized for TikTok, using AI to create creative video ideas, generate transformation-based scripts, and produce videos. The workflow also automates the uploading of these videos to TikTok, making it an efficient solution for content creators looking to scale their content creation.

### Key Features

- **Automated Content Generation**: AI-powered creative ideas, environment prompts, and sound suggestions for videos.
- **Video Creation with VEO3**: Using the VEO3 API, the tool generates cinematic transformation videos optimized for TikTok’s 9:16 aspect ratio.
- **Google Sheets Integration**: Save and manage video ideas and metadata within Google Sheets for tracking and referencing.
- **TikTok Upload Automation**: Directly upload the generated videos to TikTok for immediate sharing and engagement.

## Workflow

The workflow consists of the following major steps:

1. **Trigger Content Generation**: Initiate daily content generation with a scheduled trigger.
2. **Generate Creative Video Ideas**: Use AI to come up with unique before/after transformation concepts, including captions, environments, and sound prompts.
3. **Format and Generate Video**: Use VEO3 API to generate the video based on the structured AI input.
4. **Rendering and Download**: Wait for the rendering of the video and download it once it’s complete.
5. **Upload to TikTok**: Automatically upload the final video to TikTok for publishing.
6. **Save Metadata**: Store the idea, environment, caption, and video URL in Google Sheets for easy access and record-keeping.

## Installation

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/yourusername/Generate-AI-Viral-Videos-with-VEO3-and-Upload-to-TikTok.git
   cd Generate-AI-Viral-Videos-with-VEO3-and-Upload-to-TikTok
   ```

2. **Setup n8n Workflow**:

   - Import the provided workflow into your [n8n](https://n8n.io/) instance.
   - Ensure that you have the necessary API keys set up for OpenAI, Google Sheets, and VEO3.
   - Install the required community nodes in n8n (`@blotato/n8n-nodes-blotato`).

3. **API Keys Setup**:

   - OpenAI API Key: [Get OpenAI API Key](https://platform.openai.com/api-keys).
   - VEO3 API Key: [Sign up at Kie](https://api.kie.ai).
   - Google Sheets API: Set up the Google Sheets API credentials and link them in n8n.

4. **Running the Workflow**:

   - Trigger the workflow based on your scheduling preferences (daily or as needed).
   - The workflow will generate, render, and upload videos to TikTok automatically.

## Technologies Used

- **n8n**: Workflow automation tool for orchestrating the process.
- **OpenAI**: For generating creative content ideas.
- **VEO3**: For cinematic video generation.
- **Google Sheets API**: For storing and managing metadata.
- **TikTok API (via Blotato)**: For uploading videos to TikTok.

## Contributing

Feel free to fork the repository and submit pull requests. Ensure that your changes are well-documented and follow the project's structure.
