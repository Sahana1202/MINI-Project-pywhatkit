# MINI-Project-pywhatkit
import customers
import followup

print("===================================")
print("  CUSTOMER FOLLOW-UP SYSTEM")
print("  Using PyWhatKit (WhatsApp)")
print("===================================\n")

hour = int(input("Enter hour (24-hour format): "))
minute = int(input("Enter starting minute: "))

for customer in customers.customers:
    followup.send_followup(
        customer["phone"],
        customer["name"],
        customer["product"],
        hour,
        minute
    )
    minute += 1   # 1 minute gap between messages

print("\nAll follow-up messages scheduled successfully!")
print("Make sure WhatsApp Web is logged in.")
