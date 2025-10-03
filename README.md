"""
Ubuntu_Requests - Image Fetching Script
---------------------------------------

📌 Project Overview:
This Python script fetches an image from the web and saves it locally.
It was built following the Ubuntu principles:

- Community → Connects to the wider web community by fetching resources.
- Respect   → Handles errors gracefully without crashing.
- Sharing   → Organizes fetched images into a dedicated folder.
- Practicality → Provides a useful tool for downloading images easily.

🚀 How to Use:
1. Install requirements:
   pip install requests

2. Run the script:
   python fetch_image.py

3. Enter a valid image URL when prompted, e.g.:
   https://upload.wikimedia.org/wikipedia/commons/3/3f/Fronalpstock_big.jpg

   👉 If you press ENTER without typing anything, the script will use
   the sample image above by default.

4. The image will be saved in the `Fetched_Images/` folder.

⚡ Error Handling:
- Invalid URL format
- Connection errors
- Timeout issues
- HTTP errors (404, 500, etc.)
- Unexpected exceptions

✅ Example Output:
Enter the image URL: 
(no input, default used)
✅ Image saved successfully at: Fetched_Images/Fronalpstock_big.jpg

Author: Your Name (replace with real name)
GitHub: https://github.com/YourUsername
"""

import os
import requests
from urllib.parse import urlparse
import uuid

def fetch_image():
    # Ask user for URL
    url = input("Enter the image URL (press Enter to use default sample): ").strip()

    # Default sample image if user leaves input blank
    if not url:
        url = "https://upload.wikimedia.org/wikipedia/commons/3/3f/Fronalpstock_big.jpg"
        print("ℹ️ Using default sample image...")

    # Create directory if it doesn't exist
    save_dir = "Fetched_Images"
    os.makedirs(save_dir, exist_ok=True)

    try:
        # Fetch the image
        response = requests.get(url, timeout=10)
        response.raise_for_status()  # Raise HTTPError for bad status codes

        # Extract filename from the URL
        parsed_url = urlparse(url)
        filename = os.path.basename(parsed_url.path)

        # If no filename found, generate one
        if not filename:
            filename = f"image_{uuid.uuid4().hex}.jpg"

        # Save the file in binary mode
        file_path = os.path.join(save_dir, filename)
        with open(file_path, "wb") as f:
            f.write(response.content)

        print(f"✅ Image saved successfully at: {file_path}")

    except requests.exceptions.MissingSchema:
        print("❌ Invalid URL format. Please include http:// or https://")

    except requests.exceptions.ConnectionError:
        print("❌ Connection failed. Please check your internet connection.")

    except requests.exceptions.Timeout:
        print("❌ The request timed out. Try again later.")

    except requests.exceptions.HTTPError as http_err:
        print(f"❌ HTTP error occurred: {http_err}")

    except Exception as e:
        print(f"❌ An unexpected error occurred: {e}")

if __name__ == "__main__":
    fetch_image()


if __name__ == "__main__":
    fetch_image()
