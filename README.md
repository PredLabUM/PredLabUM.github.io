# PredLab Wiki

Public guides, tutorials, and resources from PredLab at Maastricht University.

**Visit the wiki:** https://predlabum.github.io/

## Contributing

Current lab organization members can edit files and push changes directly to `main`. Every push builds and publishes the wiki through GitHub Actions. You can also open an issue or pull request if you would like feedback.

- Write guides as Markdown or Quarto (`.qmd`) files in `guides/`.
- Add tutorials, including Jupyter notebooks (`.ipynb`), in `tutorials/`.
- Add new pages to the sidebar in `_quarto.yml`.
- Only add content intended for public access. The lab's private manual remains separate.

See the [contributing guide](https://predlabum.github.io/contributing.html) for more information.

## Preview locally

Install [Quarto](https://quarto.org/docs/get-started/), clone the repository, and run:

```sh
quarto preview
```

To build the whole site, run `quarto render`. Notebook rendering requires a Python installation with Jupyter, `nbformat`, and `nbconvert`. The site uses saved notebook outputs and does not run notebook code during publishing. Run notebooks and save their outputs before committing.

## Interactive notebooks

The [MNE-Python EEG tutorial](https://predlabum.github.io/tutorials/loading-eeg.html) includes a Binder launch button. Binder installs the dependencies in `binder/requirements.txt` and opens the notebook in a temporary browser session. Download any work you want to keep before leaving the session.
