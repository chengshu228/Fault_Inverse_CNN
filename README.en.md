[简体中文](https://github.com/chengshu228/Fault_Inverse_CNN/blob/main/README.md)　|　[**English**](https://github.com/chengshu228/Fault_Inverse_CNN/blob/main/README.en.md)

# Fault inversion from three-component surface displacements

**A 51 × 51 grid with three displacement components per station goes in. Nine continuous fault parameters come out.** The experiments use simulated displacements to compare convolutional and fully connected networks for the inverse problem.

[Research overview](https://chengshu228.github.io/en/projects/fault/) · [Forward-model notes](code_station/说明.md) · [CNN](main_CNN.py) · [Feedforward network](main_BP.py) · [Sample CSV](x_new.csv)

## How a training pair is made

1. **Define the source and grid.** [inp.py](code_station/inp.py) prepares forward-model inputs and [station.py](code_station/station.py) handles the station layout.
2. **Simulate displacement.** Follow the [EDCMP workflow](code_station/说明.md) and convert displacement and source records with [disp_csv.py](code_station/disp_csv.py) and [inp_csv.py](code_station/inp_csv.py).
3. **Pair inputs and targets.** Inspect [merge_data.py](merge_data.py) and [merge_input_data_mean.py](merge_input_data_mean.py). Keep station and parameter order consistent across versions.
4. **Fit the inverse mapping.** [main_CNN.py](main_CNN.py) selects columns `[:, 2:5]`, scales the values and reshapes them to `(N, 51, 51, 3)`. Targets have shape `(N, 9)`.

## Check the sample and prepare data

Check the supplied CSV from the repository root with Python 3.

```bash
python3 - <<'PY'
import csv
with open("x_new.csv", newline="") as f:
    rows = list(csv.reader(f))
print(len(rows), sorted({len(row) for row in rows}), 51 * 51)
PY
```

The output is `82 [5] 2601`. This sample illustrates a five-column layout. The [CNN](main_CNN.py) expects 2,601 ordered stations per grid and uses the last three columns as displacement components.

To prepare training data, follow the [EDCMP notes](code_station/说明.md), preserve station ordering when merging outputs, and pair each grid with its nine target parameters. Supply `inputdata_mean.pkl` and `outputdata_mean.pkl` and update the local paths. The external forward solver and full training pairs must be obtained separately.

The bundled VGG19 feature weights alone cannot predict fault parameters. See [other experiments](others/) and [GAN](GAN/) for additional models. The root `predict.py` is a separate digit-image example. Use `main_CNN.py` for fault inversion.
