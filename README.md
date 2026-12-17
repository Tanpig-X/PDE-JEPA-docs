# PDE-JEPA project website

Website source and assets for [PDE-JEPA](https://github.com/Tanpig-X/PDEJEPA).

The project website is available at **https://tanpig-x.github.io/PDEJEPA/**.
This repository is included as the `docs` submodule of the main repository;
GitHub Pages publishes it from that repository's `main` branch and `/docs` folder.

## Preview locally

From this repository's root, run:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Publish an update

1. Commit and push the website changes to this repository's `main` branch.
2. In the main PDE-JEPA repository, update the pinned website commit:

   ```bash
   git submodule update --init docs
   git -C docs fetch origin main
   git -C docs checkout --detach origin/main
   git add docs
   git commit -m "Update project website"
   git push origin main
   ```

3. Check the main repository's **pages build and deployment** workflow.

Pushing to this repository alone does not update the published website. The main
repository pins a specific commit, so website updates are published only after
that reference is updated. Keep the submodule URL public and HTTPS-accessible so
GitHub Pages can fetch it.

## License

Distributed under the [MIT license](LICENSE), carried over from the main repository.
