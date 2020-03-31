Модуль Пайтон для зчитування API

import requests

url = "https://api.covid19api.com/"

load = {}
headers= {}

response = requests.request("GET", url, headers=headers, data = load)

print(response.text.encode('utf8'))

лінк на module python(https://github.com/mikebro1111/Homework/blob/master/module.py)