# The Dancefloor as a System

Model files for the blog post *How Our Heroine Taught Her Dancefloor to Work Differential Equations*.

## Files

- **`crowd-model.xmile`**: the crowd model as a stock-and-flow simulation in [XMILE](https://docs.oasis-open.org/xmile/xmile/v1.0/xmile-v1.0.html), the open standard for system-dynamics models. It opens in Stella and other system-dynamics tools. Its `music_intensity` table plays a four-hour, five-phase night; edit the table to play a different one.
- **`crowd-cld.cld`**: the model's causal loop diagram in plain text. Each line gives one link (`A -> B: +` or `-`; `delay` marks a delay), and the last lines name the five feedback loops. You read it rather than run it.

Nobody has calibrated the model against a real crowd: it illustrates qualitative behavior, not measured fact.

## Running the model in Python

Install [PySD](https://pysd.readthedocs.io/):

```bash
pip install pysd
```

Then run the night and look at the results:

```python
import pysd

model = pysd.read_xmile("crowd-model.xmile")
results = model.run()  # a pandas DataFrame, one row per 15 seconds of the 240-minute night
print(results[["Dancers", "Energy", "Trust"]].tail())

# Try a different crowd by overriding a parameter, e.g. less numbing from habituation:
less_numb = model.run(params={"numbing": 0.2})
```
