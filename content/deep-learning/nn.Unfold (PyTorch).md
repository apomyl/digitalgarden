---
publish: true
created: 2026-11-17T12:34:31.140Z
modified: 2026-11-19T12:00:27.206Z
tags:
  - deeplearning
  - pytorch
---

> [!definition]
>
> ```python
> class torch.nn.Unfold(kernel_size, dilation=1, padding=0, stride=1)
> ```

```python
def patchify(batch: torch.Tensor, x_size: int, y_size: int) -> torch.Tensor:
    # Slide a non-overlapping window of size (y_size, x_size) across the image
    unfold = nn.Unfold(kernel_size=(y_size, x_size), stride=(y_size, x_size))
    
    # Output shape from unfold is (B, C * y_size * x_size, num_patches) -> (B, 192, 16)
    patches = unfold(batch)
    
    # Swap the last two dimensions to get (B, num_patches, C * y_size * x_size) -> (B, 16, 192)
    return patches.transpose(1, 2)
```

#### References

- https://docs.pytorch.org/docs/2.14/generated/torch.nn.Unfold.html
