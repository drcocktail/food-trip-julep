[![A city in three dishes · Plate 14 of 30](https://raw.githubusercontent.com/drcocktail/drcocktail/main/plates/14.png)](https://github.com/drcocktail/drcocktail/blob/main/ATLAS.md)

# Food Trip · Julep

Build a one-day food tour with Julep using local weather, regional dishes and restaurant search.

Built for the Julep AI Engineering Intern selection process. Follow the [workflow](foodie_tour_task.yaml) from a weather lookup to three local dishes and the restaurants that serve them.

## Architecture

The application is architected around a **task-driven workflow** using Julep, which is more robust and scalable than a simple chatbot. The core logic is defined declaratively in `foodie_tour_task.yaml` rather than being hard-coded in a prompt.

The workflow proceeds in the following steps, running operations for multiple cities in parallel to ensure efficiency:
1.  **Fetch Weather:** Gets the current weather for each city using the OpenWeatherMap integration.
2.  **Suggest Iconic Dishes:** Prompts the LLM to suggest 3 weather-appropriate iconic dishes for each city.
3.  **Find Restaurants:** Uses the Google Custom Search API to find top-rated, authentic restaurants for each suggested dish.
4.  **Generate Narrative Tour:** In the final step, a specialized LLM prompt crafts a delightful "foodie tour" narrative for each city, weaving together the weather, dishes, and restaurant suggestions for breakfast, lunch, and dinner.

## Setup Instructions

To run this project, you need Python 3 and a few API keys. The setup script will guide you through creating the necessary `.env` file.

### 1. Clone the Repository

```bash
git clone https://github.com/drcocktail/food-trip-julep
cd food-trip-julep
```

### 2. Install Dependencies

It's recommended to use a virtual environment.

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure API Keys

This project requires API keys to function.

1.  Find the `env_example.txt` file in the root directory.
2.  Rename or copy it to a new file named `.env`.
3.  Open the `.env` file and add your API keys.

The file requires the following keys:

*   **`JULEP_API_KEY`** (Required): Get from the [Julep Dashboard](https://dashboard.julep.ai).
*   **`OPENWEATHERMAP_API_KEY`** (Required): Get a free key from [OpenWeatherMap API](https://openweathermap.org/api).
*   **`BRAVE_API_KEY`**: Use your own search credentials when configuring the workflow.

### 4. Run the Application

Once your `.env` file is configured, you can run the main application:

```bash
python app.py
```

The script will create a new Julep agent, execute the foodie tour task for the cities defined in `app.py` (Paris, Tokyo, Mumbai), and print the final, formatted plan to the console.

## Files

*   `app.py`: The main entry point of the application. It handles agent creation and task execution.
*   `foodie_tour_task.yaml`: Defines the entire multi-step Julep workflow. This is the core logic of the application.
*   `requirements.txt`: A list of necessary Python packages.
*   `env_example.txt`: An example file showing the required environment variables.
*   `README.md`: This file.
