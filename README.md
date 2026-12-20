# awesome-dotnet

.NET resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [learn.microsoft.com/dotnet](https://learn.microsoft.com/dotnet/)
- [learn.microsoft.com/aspnet/core](https://learn.microsoft.com/aspnet/core/)
- [learn.microsoft.com/ef/core](https://learn.microsoft.com/ef/core/)
- [xunit.net](https://xunit.net/)

## Practical comparison

Create a minimal order endpoint with an injected clock. Check cancellation while fetching an order.

Compare route handlers with controllers for validation and integration tests.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
