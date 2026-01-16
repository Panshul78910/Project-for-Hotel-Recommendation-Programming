# -*- coding: utf-8 -*-
"""
Created on Mon Apr 14 02:30:05 2025

@author: ngqin
"""

import pandas as pd
import math
import os
from tabulate import tabulate
from PIL import Image
import geocoder  # For GPS location detection

def load_hotels_from_excel(file_path='hotels_data.xlsx'):
    """Load hotel data from Excel file"""
    df = pd.read_excel(file_path)
    hotels = []
    
    for _, row in df.iterrows():
        # Parse reviews
        reviews = []
        if 'reviews' in df.columns and pd.notna(row['reviews']):
            reviews = [
                {"rating": int(parts[0]), "comment": parts[1] if len(parts) > 1 else ""}
                for review in row['reviews'].split(';') 
                if ':' in review 
                for parts in [review.split(':', 1)]
                if parts[0].isdigit()
            ]

        avg_rating = sum(review["rating"] for review in reviews) / len(reviews) if reviews else 0
        
        available_rooms = [
            room_type for room_type in ['Single', 'Deluxe', 'Superior'] 
            if pd.notna(row.get(f'{room_type}_Price'))
        ]
        room_types = ", ".join(available_rooms) if available_rooms else "Not specified"

        hotel = {
            "name": row['name'],
            "lat": row['lat'],
            "lon": row['lon'],
            "single_price": row.get('Single_Price'),
            "deluxe_price": row.get('Deluxe_Price'),
            "Room Type Available": room_types,
            "Gym": row['Gym'],
            "Breakfast": row['Breakfast'],
            "nearest_mrt": row.get('Nearest MRT Station', "Not specified"),
            "reviews": reviews,
            "avg_rating": avg_rating,
            "images": {
                category: [img.strip() for img in str(row[f"{category}_Images"]).split(';')] 
                if f"{category}_Images" in df.columns and pd.notna(row[f"{category}_Images"]) 
                else []
                for category in ['Single', 'Deluxe', 'Gym']
            }
        }
        hotels.append(hotel)
    return hotels

def calculate_distance(lat1, lon1, lat2, lon2):
    """Calculate distance between two coordinates in km"""
    R = 6371  # Earth radius in km
    dlat = math.radians(lat2 - lat1)
    dlon = math.radians(lon2 - lon1)
    a = math.sin(dlat/2)**2 + math.cos(math.radians(lat1)) * math.cos(math.radians(lat2)) * math.sin(dlon/2)**2
    return R * 2 * math.atan2(math.sqrt(a), math.sqrt(1-a))

def display_hotel_images(hotel):
    """Display images for a hotel by category"""
    available_categories = {k: v for k, v in hotel['images'].items() if v}
    
    if not available_categories:
        print("\nNo images available for this hotel")
        return
    
    print(f"\nImage Categories for {hotel['name']}:")
    for i, category in enumerate(available_categories.keys(), 1):
        print(f"{i}. {category} ({len(available_categories[category])} images)")
    
    if (choice := input("\nChoose category number (0 to go back): ")) == '0':
        return
        
    try:
        category = list(available_categories.keys())[int(choice)-1]
        print(f"\nShowing {category} images:")
        for img_name in available_categories[category]:
            img_path = os.path.join('hotel_images', img_name)
            if os.path.exists(img_path):
                Image.open(img_path).show()
                print(f"- Displayed: {img_name}")
            else:
                print(f"- Image not found: {img_path}")
    except (ValueError, IndexError):
        print("Invalid choice. Please try again.")

def display_hotel_reviews(hotel):
    """Display reviews for a hotel"""
    if not hotel['reviews']:
        print("\nNo reviews available for this hotel")
        return
    
    print(f"\nReviews for {hotel['name']} (Average Rating: {hotel['avg_rating']:.1f}/5):")
    print("-" * 60)
    for i, review in enumerate(hotel['reviews'], 1):
        stars = "★" * review['rating'] + "☆" * (5 - review['rating'])
        print(f"{i}. {stars} - {review['comment']}")
    print("-" * 60)
    input("\nPress Enter to continue...")

def show_hotel_details(hotel):
    """Show detailed information about a hotel"""
    print(f"\nHotel: {hotel['name']}")
    
    if hotel['single_price'] is not None:
        print(f"Single Room: SGD {hotel['single_price']}")
    if hotel['deluxe_price'] is not None:
        print(f"Deluxe Room: SGD {hotel['deluxe_price']}")
    
    print(f"Rating: {hotel['avg_rating']:.1f}/5 ({len(hotel['reviews'])} reviews)")
    print(f"Room Types: {hotel['Room Type Available']}")
    print(f"Gym: {hotel['Gym']}")
    print(f"Breakfast: {hotel['Breakfast']}")
    print(f"Nearest MRT: {hotel['nearest_mrt']}")
    
    while True:
        print("\nOptions:")
        print("1. View images")
        print("2. Read reviews")
        print("3. Return to hotel list")
        
        if (choice := input("Choose an option (1-3): ")) == "1":
            display_hotel_images(hotel)
        elif choice == "2":
            display_hotel_reviews(hotel)
        elif choice == "3":
            break
        else:
            print("Invalid choice")

def display_hotels(hotels, user_lat=None, user_lon=None, sort_by=None, descending=False):
    """Display list of hotels with optional sorting"""
    if not hotels:
        print("\nNo hotels match your criteria.")
        return False
    
    # Calculate distances if coordinates are provided
    if user_lat and user_lon:
        for hotel in hotels:
            hotel['distance'] = calculate_distance(user_lat, user_lon, hotel['lat'], hotel['lon'])
    
    # Apply sorting if specified
    if sort_by:
        if sort_by == "single_price":
            hotels.sort(key=lambda x: float('inf') if x['single_price'] is None else x['single_price'], reverse=descending)
        elif sort_by == "deluxe_price":
            hotels.sort(key=lambda x: float('inf') if x['deluxe_price'] is None else x['deluxe_price'], reverse=descending)
        elif sort_by == "distance" and user_lat and user_lon:
            hotels.sort(key=lambda x: x['distance'], reverse=descending)
        elif sort_by == "rating":
            hotels.sort(key=lambda x: x['avg_rating'], reverse=descending)
        elif sort_by == "name":
            hotels.sort(key=lambda x: x['name'], reverse=descending)
    
    # Prepare and display table
    table_data = []
    for i, hotel in enumerate(hotels, 1):
        distance = f"{hotel['distance']:.1f} km" if 'distance' in hotel else "N/A"
        rating_display = f"{hotel['avg_rating']:.1f}/5" if hotel['reviews'] else "No reviews"
        single_price = f"SGD {hotel['single_price']}" if hotel['single_price'] is not None else "N/A"
        deluxe_price = f"SGD {hotel['deluxe_price']}" if hotel['deluxe_price'] is not None else "N/A"
        
        table_data.append([
            i, hotel['name'], single_price, deluxe_price, distance, 
            rating_display, hotel['Room Type Available'],
            hotel['Gym'], hotel['Breakfast'], hotel['nearest_mrt']
        ])
    
    # Add sorting indicator to header
    headers = ["#", "Hotel Name", "Single Price", "Deluxe Price", "Distance", 
               "Rating", "Room Types", "Gym", "Breakfast", "Nearest MRT"]
    
    if sort_by:
        sort_indicator = "↓" if descending else "↑"
        if sort_by == "name":
            headers[1] += f" {sort_indicator}"
        elif sort_by == "single_price":
            headers[2] += f" {sort_indicator}"
        elif sort_by == "deluxe_price":
            headers[3] += f" {sort_indicator}"
        elif sort_by == "distance":
            headers[4] += f" {sort_indicator}"
        elif sort_by == "rating":
            headers[5] += f" {sort_indicator}"
    
    print("\nAvailable Hotels:")
    print(tabulate(table_data, headers=headers, tablefmt="grid"))
    
    # Hotel selection menu
    while True:
        choice = input("\nEnter hotel number to view details (0 to continue): ")
        if choice == '0':
            break
        try:
            if 0 <= (index := int(choice) - 1) < len(hotels):
                show_hotel_details(hotels[index])
            else:
                print("Invalid selection")
        except ValueError:
            print("Please enter a valid number")
    
    return True

def filter_hotels(hotels, filter_type, filter_value, user_lat=None, user_lon=None):
    """Filter hotels based on criteria"""
    filtered = []
    
    for hotel in hotels:
        if filter_type == "single_price" and hotel['single_price'] is not None and hotel['single_price'] <= filter_value:
            filtered.append(hotel)
        elif filter_type == "deluxe_price" and hotel['deluxe_price'] is not None and hotel['deluxe_price'] <= filter_value:
            filtered.append(hotel)
        elif filter_type == "distance" and user_lat and user_lon and calculate_distance(user_lat, user_lon, hotel['lat'], hotel['lon']) <= filter_value:
            filtered.append(hotel)
        elif filter_type == "rating" and hotel['avg_rating'] >= filter_value:
            filtered.append(hotel)
        elif filter_type == "room_type" and filter_value.lower() in hotel['Room Type Available'].lower():
            filtered.append(hotel)
        elif filter_type == "gym" and hotel['Gym'].lower() == filter_value.lower():
            filtered.append(hotel)
        elif filter_type == "breakfast" and hotel['Breakfast'].lower() == filter_value.lower():
            filtered.append(hotel)
        elif filter_type == "mrt" and filter_value.lower() in hotel['nearest_mrt'].lower():
            filtered.append(hotel)
    
    return filtered

def get_current_location():
    """Try to get current location using GPS, fall back to manual entry"""
    try:
        print("\nAttempting to detect your current location...")
        g = geocoder.ip('me')
        if g.latlng:
            print("Location detected successfully!")
            return g.latlng[0], g.latlng[1]
        else:
            print("Could not automatically detect location.")
            return get_user_location()
    except Exception as e:
        print(f"Location detection error: {e}")
        return get_user_location()

def get_user_location():
    """Get user location through manual options"""
    print("\nLocation options:")
    print("1. Use default location (Changi Airport)")
    print("2. Enter coordinates manually")
    print("3. Try to detect my current location again")
    
    while True:
        choice = input("Choose option (1-3): ")
        if choice == "1":
            return 1.2922, 103.7764  # Changi Airport coordinates
        elif choice == "2":
            try:
                lat = float(input("Enter latitude (e.g. 1.2922): "))
                lon = float(input("Enter longitude (e.g. 103.7764): "))
                return lat, lon
            except ValueError:
                print("Please enter valid numbers")
        elif choice == "3":
            return get_current_location()
        else:
            print("Invalid choice, please try again")

def main():
    """Main program function"""
    print("Singapore Hotel Finder")
    os.makedirs("hotel_images", exist_ok=True)
    
    try:
        hotels = load_hotels_from_excel()
        if not hotels:
            print("No hotel data found. Please check your Excel file.")
            return
    except Exception as e:
        print(f"Error loading hotel data: {e}")
        return
    
    # Get user location - tries GPS first, falls back to manual entry
    user_lat, user_lon = get_current_location()
    print(f"\nCurrent Location: Latitude {user_lat:.4f}, Longitude {user_lon:.4f}")
    
    current_results = hotels.copy()
    current_sort = None
    current_descending = False
    
    # Filter options
    filter_options = {
        "1": {"name": "Single Room Price", "type": "single_price", "prompt": "Enter maximum single room price (SGD): "},
        "2": {"name": "Deluxe Room Price", "type": "deluxe_price", "prompt": "Enter maximum deluxe room price (SGD): "},
        "3": {"name": "Distance", "type": "distance", "prompt": "Enter maximum distance (km): "},
        "4": {"name": "Rating", "type": "rating", "prompt": "Enter minimum rating (1-5): "},
        "5": {"name": "Room Type", "type": "room_type", "prompt": "Enter room type (Deluxe/Single): "},
        "6": {"name": "Gym", "type": "gym", "prompt": "Filter by gym availability (Available/NIL): "},
        "7": {"name": "Breakfast", "type": "breakfast", "prompt": "Filter by breakfast (Available/NIL): "},
        "8": {"name": "MRT Station", "type": "mrt", "prompt": "Enter MRT station name: "}
    }

    while True:
        display_hotels(
            current_results, 
            user_lat, 
            user_lon, 
            current_sort, 
            current_descending
        )
        
        print("\nOptions:")
        print("1. Apply filters")
        print("2. Sort by Single Price (High to Low)")
        print("3. Sort by Deluxe Price (High to Low)")
        print("4. Sort by Rating (High to Low)")
        print("5. Sort by Distance (Near to Far)")
        print("6. Reset all filters/sorting")
        print("7. Change location")
        print("8. Exit")
        
        choice = input("Choose an option (1-8): ")
        
        if choice == "8":
            print("Thank you for using our Hotel Finder!")
            break
        elif choice == "7":
            user_lat, user_lon = get_user_location()
            current_results = hotels.copy()
            current_sort = None
        elif choice == "6":
            current_results = hotels.copy()
            current_sort = None
            current_descending = False
            print("\nAll filters and sorting reset")
        elif choice == "1":
            while True:
                print("\nAvailable Filters:")
                for key, option in filter_options.items():
                    print(f"{key}. {option['name']}")
                print("0. Done filtering")
                
                if (filter_choice := input("\nChoose filter to apply (1-8) or 0 to finish: ")) == "0":
                    break
                elif filter_choice in filter_options:
                    option = filter_options[filter_choice]
                    try:
                        value = input(option["prompt"])
                        if option["type"] in ["single_price", "deluxe_price", "distance", "rating"]:
                            value = float(value)
                        
                        current_results = filter_hotels(
                            current_results, 
                            option["type"], 
                            value, 
                            user_lat if option["type"] == "distance" else None, 
                            user_lon if option["type"] == "distance" else None
                        )
                        
                        if not current_results:
                            print("No hotels match this criteria. Filter not applied.")
                            current_results = filter_hotels(
                                hotels, 
                                option["type"], 
                                value, 
                                user_lat if option["type"] == "distance" else None, 
                                user_lon if option["type"] == "distance" else None
                            )
                            break
                    except ValueError:
                        print("Invalid input. Filter not applied.")
                else:
                    print("Invalid choice")
        elif choice in ["2", "3", "4", "5"]:
            if choice == "2":
                current_sort = "single_price"
                current_descending = True
            elif choice == "3":
                current_sort = "deluxe_price"
                current_descending = True
            elif choice == "4":
                current_sort = "rating"
                current_descending = True
            elif choice == "5":
                current_sort = "distance"
                current_descending = False  # Near to Far is ascending
            print(f"\nResults sorted by {current_sort} {'High to Low' if current_descending else 'Near to Far'}")
        else:
            print("Invalid choice")

if __name__ == "__main__":
    main()
