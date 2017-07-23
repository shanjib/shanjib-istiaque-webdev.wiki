## Problem and Solution ##

Everyone knows that regular exercise is vital to overall health. Not everyone knows the best way to go about exercising. There's so much advice, not all of it medically accurate, out there that it can be confusing and you might not know where to start. You could hire a personal trainer who can assess you and plan a good workout for you, but personal trainers are expensive and not everyone can afford them.

My idea to combat this is to create a site where people can share workouts they've done. They can create a workout with different goals in mind, such as weight loss, strength training, endurance, aesthetic, etc. They can make it known that their workout is good for an overweight person whose trying to lose weight for the first time, or that the workout is better for someone who used to be athletic when they were younger, but have't kept it up in recent years. Along with these workouts, there would be an ability to track your progress, both while you're working out and through the weeks. Groups can also use this to track their workouts for a class, or for a personal trainer to keep track of their clients.

For exercises, the [wger Workout Manager](https://www.programmableweb.com/api/wger-workout-manager) has an API that lists tons of exercises. The workout maker would be an organized wrapper for the API.

### Domain Objects ###

1. Workouts would be one domain object. They can be created, edited, and saved to your profile. The progress through a workout would also be saved through the tracker.

2. The tracker would be another domain object. It interacts with the workouts to mark how a profile is progressing through a workout and how they've improved over time.

3. A user profile would be an important domain object as that's where the information is stored. The user's created workouts would be saved under there, as well as workouts the user is currently doing.

4. A group would be a less used domain object, simply a collection of users with a group leader. The group leader could assign one workout to all other users, or assign specific workouts to specific users.

### Human User ###

1. A regular Joe-schmoe would be the simple user. Someone who doesn't know anything about exercise. He or she can create a profile that states as such, which would turn off the option to create/edit workouts (which can be later turned back on if they desire) and simply use the tracker for their workouts. They could interact with group leaders if they choose to join a group, but they'd mainly be interacting with the trained users, who create the workouts.

2. Someone more experienced with exercising would be a trained user. Their profile would catered to this as can create workouts for themselves or for others, and use the tracker to mark their own progress. They can also join a group, or even lead one if they so choose.

3. Group leader would be a special kind of trained user. All the ability of a trained user, but also can manage a group by assigning workouts to specific or all users in the group.
