# List of configuration options and their effect

|  Variable        | Values           | Effect  |
| ------------- |:-------------:| -----:|
| `save_model`      | `True/False` | Defines if checkpoints of learners are saved |
| `save_model_interval`      | `int` | Defines time step interval at which checkpoints of learners are saved |
| `--config`      | `qmix` | Defines the deployed algorithm |
| `runner`      | `parallel/episode` | Defines if multiple environments should be spawned to step parallel |
| `batch_size`      | `int` | Defines batch size of parallel run environments |
| `batch_size_run`      | `int` |  |

