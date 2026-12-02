title = input("Enter event title: ")
year = input("Enter year: ")
month = input("Enter month: ")
day = input("Enter day: ")

month_name = datetime.strptime(month, "%m").strftime("%B")

event_title = title.upper()
formatted_date = f"{month_name} {day}, {year}"

print("\nFormatted Output:")
print(f"Event: {event_title}")
print(f"Date: {formatted_date}")
print(f"Year: {year}")
print(f"Month: {month_name}")
print(f"Day: {day}")
