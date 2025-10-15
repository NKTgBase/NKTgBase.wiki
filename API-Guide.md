# Using the NKTgLaw API

**## Endpoint**
`POST /compute`

**### Request**

```
{
  "x": 2.0,
  "v": 3.0,
  "m": 5.0,
  "dm_dt": 0.1
}

```
**Response**

```
{
  "p": 15.0,
  "NKTg1": 30.0,
  "NKTg2": 1.5,
  "tendency": "positive"
}

```
Use Swagger UI at http://localhost:8080 for interactive testing.

**🧪 Testing**

**Testing NKTgLaw**
**Per-language tests**
Each client has its own test file under clients/<lang>/tests/.

**Unified test**
Run:
```
python tests/test_clients.py
```
to verify all clients produce consistent output.

**Edge cases**
See:

```
tests/test_edge.cpp

```
for zero, negative, and large value scenarios.