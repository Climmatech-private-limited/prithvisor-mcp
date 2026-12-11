---
name: weather-forecast
description: Get weather forecasts with PrithVisor Weather. Use when the user asks what the weather will be somewhere (temperature, rain, wind, humidity, clouds), whether to expect rain or heat on a day, or how forecast models compare for a place.
---

# Weather forecasts with PrithVisor Weather

1. Work out the place and the time the user means. Use the place's latitude and longitude; if the name is ambiguous
   (two towns of the same name), ask once.
2. Choose a model. Call `list_models` when you are unsure which models exist today or which variables a model has:
   the list changes, and a model whose newest run is too old is left out. For India, AIRAVAT SANGAM and AIRAVAT LITE
   are ClimMaTech's own models; elsewhere GFS or ECMWF are good defaults. To compare, ask two or three models.
3. Call `get_forecast` with `product` (the model id from `list_models`), `latitude`, `longitude` and, if the default
   set is not what the user needs, `variables`.
4. The first 5 forecasts in a conversation need no key, and each reply says how many are left. When `get_forecast`
   says they are used up, the user needs a free key:
   - Send them to https://prithvisor.climmatech.com/api/free: they get one in a minute by confirming their email. Use the key
     they give you as `api_key`.
   - Or get it for them: ask for their email and, in one sentence, what they want forecasts for. Keys made this way are for
     non-commercial use only (personal projects, research, teaching, apps without subscriptions or adverts); never
     set `non_commercial` to true unless that fits. For a business, send them to https://prithvisor.climmatech.com/api/commercial.
   - Call `request_api_key`. Tell the user to open the email from no-reply@climmatech.com and press Confirm, and to
     look in spam if it is not in the inbox.
   - Call `collect_api_key` with the `poll_token` every few seconds until it says `ready`, then repeat the forecast
     with the key as `api_key`. Never make up an email address.
5. Read the reply before you answer:
   - `times` are in UTC: give the user their local time.
   - Convert with the `units` in the reply: temperature comes in K (subtract 273.15 for °C), wind in m/s
     (times 3.6 for km/h), rain in mm.
   - Answer the question in a few sentences or a small table; never paste the raw lists.
   - Show the `credit` from the reply where you show the numbers. The data's licence asks for it.
6. If the answer is 503 with a wait, wait that long and try once more. If it says a limit is reached, `get_key_usage`
   shows what the key has used and when it resets.

A forecast is not a certainty. For severe weather, point the user to the official warnings for their country (in
India, the IMD).
