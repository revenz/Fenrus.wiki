## How it works
The home assistant smart app uses the home assistant template API shown [here](https://developers.home-assistant.io/docs/api/rest/) under POST /api/template
![image](https://user-images.githubusercontent.com/77850077/156465934-fc6209d0-754c-4647-99aa-e72a20884f37.png)


## How to get your apikey (Long Lived Access Token)
Open HA,
click on your profile in bottom left, 
Scroll the bottom until you see "Long-Lived Access Tokens", 
then select create new token and copy this into fenrus

## What are the properties 
You have 2 sets of 2 properties, the stat title and the stat template
The title is what will be shown on the UI page such as 
![image](https://user-images.githubusercontent.com/77850077/156467624-f85406b3-74f2-4495-87ac-647ae76ac72a.png)
resulting in that same 'Lights ON' appearing on home screen
![image](https://user-images.githubusercontent.com/77850077/156467727-17df54a7-e9bd-4580-b3ba-a5fcc6b89201.png)

The stat template is what is sent to your home assistant in order to retrieve a set piece of information 

## How to use it
Fenrus takes care of the API request itself you just need to provide it with your 'Template' in the template param inputs. This is the 'code' that home assistant runs to grab your data.
The documentation for this can be found [here](https://www.home-assistant.io/docs/configuration/templating) however it can be quite complex so here are some examples below, Keep note that all pieces of 'code' are surrounded by {{ }} 

You can grab something simple like the temperature of your house
{{ states.sensor.home_realfeel_temperature.state }}

You are able to mix in strings with your request such as
Paulus is at {{ states('device_tracker.paulus') }}
could return 'Paulus is at work!' (or whatever the value is of device_tracker.paulus at that time)

Returns a count of all switches that are on
{{ states.switch | selectattr('state','equalto','on') | list | count }}

Returns a count of all windows that are open (on)
{{ states.window | selectattr('state','equalto','on') | list | count }}

You can also combine multiple entries such as 
Count all switches AND all lights which are on
{{ ((states.light | list) + (states.switch | list)) | selectattr('state','equalto','on') | list | count }}


