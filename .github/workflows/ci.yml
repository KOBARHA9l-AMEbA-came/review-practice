name: CI
on: [pull_request]
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - name: Ruff
        run: ruff check variant_1_orders.py
      - name: Radon
        run: radon cc variant_1_orders.py -s
