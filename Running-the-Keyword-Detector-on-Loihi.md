This takes you through the steps needed to gather the relevant information and run the keyword detector on Loihi.

## 1. Download files with data and pre-trained parameters:
Here are figshare URLs that you can use to download the speech data:
 - `reference_params.pkl`: https://figshare.com/s/94f8ed28f747f11e9170
 - `example_data.pkl`: https://figshare.com/s/c3aa344145a6cc2d38cc
 - `test_stream.pkl`: https://figshare.com/s/4ca722942b62090f8207

Put all of these files in the same folder as `speech_demo.py` (likely the `examples` folder)

## 2. Run the demo
Make sure the loihi driver is running and you can connect to the chip. Then, 
```bash
python speech_demo.py
```
For more information on how to set up the model and train it, [see here](https://github.com/abr/telluride-nengo/wiki/Building-a-Neuromorphic-Keyword-Detector).