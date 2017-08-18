### Test case 1
1. create user 1 in trainer role
2. create workout 1
3. add exercises using search bar (search is case sensitive so search for "Bench Press" or "Squat"
4. validate that workout 1 exists and is visible to the user and is edit-able

### Test case 2
1. repeat test case 1
5. log out of user 1
6. create user 2 in regular role
7. validate that workout 1 is visible to user 2
8. validate that user 2 can add workout 1 to their account

### Test case 3
1. repeat test case 2
9. log out of user 2
10. log back in as user 1
11. alter workout 1 (delete an exercise or add a new one)
12. log out of user 1
13. log back in as user 2
14. validate that the changes to workout 1 are visible to user 2