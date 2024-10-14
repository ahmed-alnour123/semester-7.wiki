### Control system purposes:

1. regulation: remove vibrations
1. tracking (servo mechanism): like car steering wheel and breaks
1. stability

### Vibration problems:

1. cause parts wearing
1. reduce accuracy
1. reduce efficiency

a process with vibrations is called critically stable

> [!NOTE]
> Read Table 2.2 in dorf reference

we _Almost Always_ has a maximum of second order differential equations, if your model goes beyond that then it's a shitty model

friction ∝ velocity

---

Linear system must have 2 things:

1. superposition: if you add the inputs, you add the outputs
1. homogeneity: if you scaled input, you scale the output by the same factor

Linear system ≠ Linear equation <br/>
for example: $y = mx + b$ is a linear function but NOT a linear system

all equations **must** be _linearized_ and one way of doing that is by using taylor expansion, use usually go only until 1st derivative

---

in old courses we used `X` for input and `H` for transfer function <br/>
now we use `R` (_request_) for input and `K` for transfer function

| Old courses | this course |
| ----------- | ----------- |
| x(t)        | r(t)        |
| X(s)        | R(s)        |
| h(t)        | k(t)        |
| H(s)        | K(s)        |

transfer function is also called _gain_ and it can be _dimensionless_, depending on the units of input and output

---

we have 2 states in any system:

1. transient state
1. steady state

in Control, we care about _transient state_ to insure it's stability, with respect to initial conditions
