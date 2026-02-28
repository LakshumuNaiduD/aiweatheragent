# aiweatheragent
🌤️ Agentic AI Weather Assistant Workshop
This project demonstrates the transition from traditional "Chatbot" AI to Agentic AI. Using Amazon Bedrock and Claude 4.5 Sonnet, we build an agent that doesn't just talk about the weather—it plans, navigates the National Weather Service (NWS) API, and executes real-world actions to retrieve live data.

🏗️ Architecture Overview
Our agent utilizes a "Reasoning-Action" loop to overcome the limitations of static training data. Instead of hardcoding locations, the agent dynamically determines coordinates and navigates a multi-step API process.

The NWS Toolchain
The National Weather Service uses a specific grid system that requires a two-step handshake:

Points API: Translates a location string or coordinates into a specific Forecast Office and Grid Square.

Forecast API: Uses the dynamically discovered Grid URL to fetch raw JSON weather data.

AI Synthesis: Processes complex technical JSON into a human-readable summary.

🛠️ Environment Setup (Own AWS Account)
If you are running this workshop independently, follow these steps to configure your environment.

1. Prerequisites
Python 3.7+: Download here.

AWS CLI: Install the CLI.

IDE: VS Code is recommended.

2. AWS Configuration
Run the following command in your terminal to link your local environment to your AWS account:

Bash
aws configure
# Default region: us-west-2 (Oregon)
# Output format: json
3. Enable Model Access
Critical Step: You must manually enable Claude models in the AWS Console.

Log in to the AWS Management Console.

Navigate to Amazon Bedrock > Model Access.

Click Manage model access and check the box for Claude 4.5 Sonnet.

Click Save changes.

4. Required IAM Permissions
Ensure your IAM user has the following policy to allow the agent to "think" and "talk" through Bedrock:

JSON
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:Converse",
                "bedrock:ListFoundationModels",
                "sts:GetCallerIdentity"
            ],
            "Resource": "*"
        }
    ]
}
🚀 Getting Started
1. Initialize the Project
Bash
mkdir agentic-ai-workshop
cd agentic-ai-workshop

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
# .venv\Scripts\activate   # Windows
2. Install Dependencies
Create a requirements.txt file and install the necessary libraries:

Bash
pip install boto3 streamlit requests Pillow
3. Run the Agent
You can run the agent in two modes:

Command Line Mode (Logic Focus)

Bash
python weather_agent_cli.py
Web Dashboard Mode (UI Focus)

Bash
streamlit run weather_agent_web.py
🧪 Test Cases
Test the agent's reasoning capabilities with these varied inputs:

Simple: "Seattle"

Specific: "90210"

Descriptive: "Largest city in California"

Complex: "National park near Homestead in Florida"

📜 Project Files
weather_agent_cli.py: The core agent logic and terminal interface.

weather_agent_web.py: The Streamlit-based visual dashboard.

requirements.txt: Python dependencies.

Next Step: If you'd like to extend this agent, would you like me to help you add Geocoding API support so it can handle locations outside the United States?

