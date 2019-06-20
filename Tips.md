# Loss is nan!

You should confirm where the nan starts from.

## When vector/matrix x has 0 and you use torch.sqrt(x)

In this case, gradient is nan.
You should use very small value epsilon (for example 1e-8).

- Example

```
import torch
import torch.nn.functional as F

x = torch.tensor([0,2,3], dtype=torch.float, requires_grad=True)
y = torch.sqrt(x)
loss = F.mse_loss(y, x)
loss.backward()
print(x.grad)
```

## exp() function

When you use torch.exp() and the value is greater than 89,
exp() is inf.
The solution is that `(value - value.max()).exp()`. 

- Example
```


```

## Check nan

```
from torch.autograd import detect_anomaly

with detect_anomaly():
```