# Uploading to pypi

These are just notes to remind me how to upload gist to pypi.

    # First, clean the repository
    make clean

    # Create a virtual environment to work in
    virtualenv /tmp/venv
    source /tmp/venv/bin/activate

    # Install additional packages
    pip install -U pip twine wheel setuptools requests[security]

    # Generate binary and source packages
    python setup.py sdist bdist_wheel

    # Use twine to simplify the process of uploading the pypi
    twine upload dist/*