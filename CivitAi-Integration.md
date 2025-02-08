### Stable Diffusion GUI - CivitAi Integration

Stable Diffusion GUI includes a **CivitAi integration** that lets you download Stable Diffusion models (checkpoints), loras, and embeddings files directly from CivitAi. This feature makes it easier to access and manage various models within the app.

![image](https://github.com/user-attachments/assets/6834e601-aff5-42ce-bb51-1212a66597a6)


#### Key Features

-   **Download Checkpoints from CivitAi**: Users can search for and download Stable Diffusion checkpoints right in the app. This provides a quick way to access popular models for generating AI images.
    
-   **Support for LORA and Embeddings**: The GUI also allows downloading and managing lora and embeddings files, which can be used for further customization.
    
-   **CivitAi API Key Support**: In the settings, users can enable or disable the CivitAi feature. By adding a CivitAi API key, users can also access models that require a CivitAi account for download.
    

#### How It Works

-   **Search and Download**: Users can search for models using keywords. Once a model is selected, it can be downloaded with a single click, as shown in the screenshots.
    
-   **Model Details**: Each model shows information like type, release date, and download count, making it easier to choose the right model.
    
-   **File Management**: Downloaded checkpoints, lora, and embeddings files appear in the file manager for easy access.

![image](https://github.com/user-attachments/assets/52dc3aba-69ce-44e1-a129-75ef70b37a31)


You can disable / enable this feature in the Settings -> CivitAi tab

![image](https://github.com/user-attachments/assets/8f9f166b-1e5e-4ddb-8da4-be64f0856414)

### How to Obtain a [CivitAi.com](http://CivitAi.com) API Key?

In the GUI, navigate to **Settings**, then select the **CivitAi** tab at the top. Follow the step-by-step instructions in the [CivitAi.com](http://CivitAi.com)[ Guide](https://education.civitai.com/civitais-guide-to-downloading-via-api/#step-by-step) to generate your CivitAI API key.

### Why Do I Need a CivitAi API Key?

Some models are restricted and can only be downloaded when the user is authenticated. These restrictions are set by the model's creator. To enable authentication, the GUI includes your API key in API requests.

The API key is securely stored in the operating system's secret store.


