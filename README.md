# SAM domain adaptation

## Project overview
Fine-tuning SAM's (Segment Anything Model | https://github.com/facebookresearch/segment-anything) mask decoder and prompt encoder on polyp segmentation task, using Kvasir SEG dataset (https://datasets.simula.no/kvasir-seg/), to perform better in this domain, and comparing it with the baseline version. Polyp segmentation matters mainly because it helps prevent colorectal cancer, one of the leading causes of cancer death. Most of these cancers develop from initially benign polyps (adenomas) over many years, so finding and removing them early interrupts the disease. The way, how segmentation of polyps helps prevent this type of cancer is that it helps automate the process of finding polyps, which can prevent situations where doctors miss them.

The project is in the form of a Jupyter Notebook.

## Results
The results of the project are included in the sam-domain-adaptation.ipynb file.

## Run
The notebook already has the results of its cells shown, so if you're interested only in seeing the results, you don't need to run notebook's cells, and you can see them by f.e. opening sam-domain-adaptation.ipynb here, on GitHub. However, if you want to run the cells by yourself or modify the notebook, follow the instructions below:

I was using Google Colab to run the notebook to speed up the execution of the notebook's cells. The code in them is suited to run on this platform, so I recommend running the project there. To do that:

1. Log into Colab.
2. Upload the notebook there.
3. Change hardware accelerator to T4 GPU to speed up the execution of notebook's cells.
4. Run all the cells in the notebook.

> [!NOTE]
> If you run notebook's cells on your own, my results analysis contained there may not be accurate to the cells' outputs.