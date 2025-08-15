
# weather_simulator.py
import random

def simulate_weather():
    temperature = random.randint(-5, 40)  # دما بین -5 تا 40
    print(f"دمای فعلی: {temperature}°C")

    if temperature < 0:
        print("❄️ هوا خیلی سرده! لباس گرم بپوش.")
    elif temperature < 15:
        print("🌤 هوا خنکه، روز خوبی داشته باشی.")
    elif temperature < 30:
        print("☀️ هوا گرم و دلپذیره!")
    else:
        print("🔥 هوا خیلی گرمه! آب زیاد بخور.")

if __name__ == "__main__":
    simulate_weather()
