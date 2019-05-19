## if __name__ == '__main__' whats this???
You should get in the habit of using this almost always.

```python
# weather_data_sender.py

class WeatherDataSender:
    def __init(self, ... ):
        # etc...
    def push_data(self):
        # etc...

# and then at the bottom:

if __name__ == "__main__":
    WeatherDataSender().push_data()
```

Anything that comes after `if __name__ == '__main__':` will be run only when you explicitly run your file, like this:

```script
> python3 weather_data_sender.py
```

However, if you import weather_data_sender.py elsewhere:

```python
import weather_data_sender.py
```
Nothing under `if __name__ == '__main__':` will be called.


