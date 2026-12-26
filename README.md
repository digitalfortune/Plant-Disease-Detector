# Plant Disease Detector

This project looks at a photo of a plant leaf and says whether it is healthy or sick, and which disease it may have. It knows apple, bell pepper, potato, and tomato leaves, and 8 kinds of disease.

## Results

| Model | Correct on 1,099 test photos |
|---|---|
| Simple model | 70.1% |
| **Neural network** | **94.8%** |

It could tell healthy leaves from sick ones 97.1% of the time.

## How to use it

1. Download all 14 notebooks into the same folder.
2. Install the tools: `pip install notebook tensorflow scikit-learn matplotlib pillow`
3. Open `14_Detect_Plant_Disease.ipynb` in Jupyter and run all the cells.

Start with `01_Introduction.ipynb` to see what each notebook does.

## Limitations

- It only knows four plants.
- It learned from leaves on plain backgrounds, so it will probably make more mistakes on outdoor photos.
- It is a school project, not a professional tool.

## Photos

The photos are a smaller selection from the [PlantVillage dataset](https://github.com/spMohanty/PlantVillage-Dataset) by Mohanty, Hughes, and Salathé (2016), shared under CC BY-SA 3.0.
