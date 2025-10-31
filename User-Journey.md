**User Journey**
1. On the frontend, the user selects a game
2. The user plays the game themselves, zero or more times
3. The user selects an algorithm
4. The user goes step by step through an interface to configure the agent
5. The user's configuration selection is formatted into a YAML file
6. That YAML file is sent via API to the backend
7. The backend runs using that YAML file (possibly creating a video of it playing the game that the user is later able to watch)
    1. OR we store results for every allowable configuration in a database and just return the matching pre-saved results, so the user doesn't have to wait for it to run
8. The backend sends back the results as a JSON file via API
9. The frontend reads in the JSON file
10. The user is shown the results as charts and statistics, with comparisons to the user's own results from playing the game themselves
11. The user can repeat steps 3-10 as many times as desired, with the charts and statistics updating to include the additional data
12. The user is given simple explanations for the differences in results (such as why changing one parameter changes the results in a specific way)
13. The user can export the data, if they want to save it or use it in another application
14. The user quits the application or returns to the game selection screen to start over with a different game
