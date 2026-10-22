# Guides

For environment setup (venv, dependencies), see the **[Setup section of README.md](https://github.com/Nafisatibrahim/unsupervised-fraud-detection-the-outliers/blob/main/README.md#setup)**. For Kaggle credentials, see **[data/README.md](https://github.com/Nafisatibrahim/unsupervised-fraud-detection-the-outliers/blob/main/data/README.md)**.

## Pushing and updating your work

You have push access to the repo directly, no need to fork.

**1. Start a new branch from up-to-date main:**

```bash
git checkout main
git pull
git checkout -b your-name
```

**2. Add your work, commit, push:**

```bash
git add 00_nafisat/
git commit -m "Add my notebook"
git push -u origin your-name
```

**3. Open a pull request** into `main` on GitHub (the push output gives you a direct link to do this).

**4. Making more changes after that** (addressing review feedback, adding more work), just commit and push again to the same branch, no `-u` needed the second time:

```bash
git add 00_nafisat/
git commit -m "Address review feedback"
git push
```

Your open PR updates automatically with the new commits, no need to open a new one.

**5. If main has moved ahead while your PR is still open** and you want the latest changes on your branch:

```bash
git checkout main
git pull
git checkout your-name
git merge main
# resolve any conflicts if they come up, then:
git push
```

**6. After your PR is merged, clean up:**

```bash
git checkout main
git pull
git branch -d your-name
```

## Running notebooks

Order matters within a method, each builds on the last:

1. `00_data_cleaning.ipynb`, downloads and cleans the data, saves a parquet file the rest of the notebooks load
2. `01_eda.ipynb`, exploration and charts
3. `02_isolation_forest.ipynb` / `05_lof.ipynb`, baseline models and fine-tuning

See the **[Task pages](https://nafisatibrahim.github.io/Unsupervised-fraud-detection-the-outliers/)** for what each week actually asks for.
