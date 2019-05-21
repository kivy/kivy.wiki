Guide for migrating existing garden packages to the new for using proper python package structure.

- Demo converting *pure-python* graph from https://github.com/kivy-garden/garden.graph to https://github.com/kivy-garden/graph
- Demo converting *cython-python* collider from https://github.com/kivy-garden/garden.collider to https://github.com/kivy-garden/collider

Here are the demo [pure-python](https://github.com/kivy-garden/flower/) and [cython-python](https://github.com/kivy-garden/cython_flower) flowers to be used as starting points for new flowers and for the migration.

Guide
-----

The following steps use the garden graph package to demonstrate how to migrate a package to the new format.

1. Create a new empty repo with the name `graph` in [garden](https://github.com/kivy-garden/).
1. In [coveralls](https://coveralls.io) sync the `kivy-garden` repos and then enable it.
1. Clone the flower demo repo, if you haven't already. Otherwise make sure it is up to date with master:
   For a pure python flower:
   ```sh
   git clone git@github.com:kivy-garden/flower.git
   ```
   or for a cython-python flower:
   ```sh
   git clone git@github.com:kivy-garden/cython_flower.git
   ```
1. Push the flower repo to github:
   ```sh
   cd flower
   git push --mirror git@github.com:kivy-garden/graph.git
   ```
1. Now clone `graph` and the original `garden.graph` locally:
   ```sh
   git clone git@github.com:kivy-garden/graph.git
   git clone git@github.com:kivy-garden/garden.graph.git
   ```
1. Merge `garden.graph` into the new `graph`:
   ```sh
   cd graph
   git remote add original ../garden.graph
   git remote update
   git merge --allow-unrelated-histories original/master
   ```

   If there are any merge conflicts, resolve them and commit.
1. Migrate the original package structure into a pythonic structure.
   1. Remove the `kivy-garden/flower` directory and make a new `kivy-garden/graph` directory.
   1. Copy all the original python modules e.g. `__init__.py` into `kivy-garden/graph`.
   1. Fix the tests in `tests/` to test the graph code.
   1. open `setup.py` and replace all instances of `flower` with `graph`.
   1. Do any remaining cleanup, e.g. duplicate license files or readme.
   1. Commit all changes.
1. Test to make sure everything works, otherwise fix and commit (make sure `pytest` is installed).
   Test install it to python and use it in your app:
   ```sh
   pip install .
   python -c "from kivy_garden.graph import Graph"
   ```
   If it's a cython flower (graph isn't), compile it first:
   ```sh
   PYTHONPATH=.:$PYTHONPATH python setup.py build_ext --inplace
   ```
   Then run the tests:
   ```sh
   PYTHONPATH=. python -m pytest tests/
   ```
1. Push to kivy-garden and remove the original garden remote
   ```sh
   git push origin master
   git remote rm original
   ```
1. Verify that the travis tests pass.
1. Archive `garden.graph`
