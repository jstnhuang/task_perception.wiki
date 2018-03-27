The *program generator* creates a program that resembles a demonstration.

Inputs:
- A sequence of `DemoStates` that represent all the extracted perceptual information for each frame of a demonstration video
- Initial poses of all the objects involved in the demonstration relative to the robot

Outputs:
- A `task_perception_msgs/Program`, which can be executed by the *program executor*.

A `Program` is a sequence of `Steps` for each arm.
There are four kinds of `Steps`:
1. `GRASP`
2. `UNGRASP`
3. `FOLLOW_TRAJECTORY`
4. `MOVE_TO_POSE`

# Segmentation
The program generator iterates through the sequence of `DemoStates` and decides which `Steps` to add or modify using a set of rules.

The rules for grasping and ungrasping are simple:
- If a hand's action transitions from `NONE` to `GRASPING`, we add a `GRASP` step to the program
- If a hand's action transitions from `GRASPING` to `NONE`, we add an `UNGRASP` step

When a person is moving an object, the generator decides whether or not it is important to follow the exact trajectory of the held object.
If so, it will add/append to a `FOLLOW_TRAJECTORY` step.
If not, it will add a `MOVE_TO_POSE` step.

We use a distance heuristic to judge whether we should follow the object's trajectory or not.
Currently, this heuristic is implemented as computing whether two objects with inflated bounding boxes are in collision.
When their inflated bounding boxes are in collision for the first time, we add a `MOVE_TO_POSE` step to move the held object.
Then, while their inflated bounding boxes continue to be collision, we add/append to a `FOLLOW_TRAJECTORY` step.

If we transition from `FOLLOW_TRAJECTORY` to `UNGRASP`, then we simply open the gripper.
This happens when the object is placed next to or inside another object.
However, the person might move an object away from another object before letting go, such as when doing a pouring or stirring action.
When the `UNGRASP` event happens, we compute the object's pose relative to its starting position, and insert a `MOVE_TO_POSE` step before the `UNGRASP`.

# Achieving generalization
We want the task imitation to generalize to different starting positions of the objects.
Each `Step` has its own way of generalizing from the demonstration.

## Grasping an object
A `GRASP` step uses a grasp planner to find a good way to grasp the object.
Currently, the grasp planner does not take kinematic feasibility into account, but it could be extended to do so.

## Moving an object
We split an object's motion into a `MOVE_TO_POSE` step and a `FOLLOW_TRAJECTORY` step.
The `MOVE_TO_POSE` step specifies the pose of the held object relative to the other object.
In this way, it matters less where the other object is.
Similarly, the object's trajectory is specified relative to the other object.
This allows us to capture motions where the trajectory is important, such as stirring motions.

When one object is being held and the other is stationary, the stationary object is the "target" object.
The held object's pose is defined relative to the target.
However, if both objects are being held, then it is not clear which is the target.
We do not address this and simply do not support scenarios where the person simultaneously moves two objects toward each other.
Instead, we assume that one object is mostly stationary and is only being held for stabilization. 
For example, a person may hold a bowl with one hand while stirring it with a spatula.
Whichever object has the shorter trajectory length while the objects are close together is the target.

## Releasing an object
If, during a demonstration, the person let go of an object far from other objects (e.g., a person pours a cup into a bowl, then places the cup back down somewhere on the table), then it is not clear where the object should move to.
In this case, we compute where the object was when the person let go relative to where the object started out, and put the object down using the same offset.