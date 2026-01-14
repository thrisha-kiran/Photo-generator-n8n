# Photo Generator

This project is a full-stack application that allows you to upload an image and a prompt, which are then sent to an n8n workflow to generate a new image.

## Setup

1.  **Install dependencies:**

    ```bash
    npm install
    ```

2.  **Configure n8n Webhook URL:**

    Open the `.env` file and replace `https://your-n8n-domain/webhook/image-generator` with your actual n8n webhook URL.

3.  **Start the backend server:**

    ```bash
    npm start
    ```

4.  **Open the application:**

    Open your web browser and go to `http://localhost:3000`.
