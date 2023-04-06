# Setup
In the **application.properties** set the properties you get from the BotFather.

`bot.username=your bot name`

`bot.apikey=your api key`

# Start
Run the main method and chat with the bot. It processes the command **/help** and prints what else you can do. The **/greeting** command prints 'hi' or 'bye.
![image](https://user-images.githubusercontent.com/837413/230503019-839e0063-a6bb-4578-bca5-71df81b9819f.png)

# Adding new commands
Let's say we want a new processor that converts messages to uppercase letters.
To do this you create a new class (compare **bot.processors.Greeting**) that extends the **bot.Processor** class and you add the **@Component** annotation. Implement the abstract methods like this and you are finished.
![image](https://user-images.githubusercontent.com/837413/230504429-b91db934-245c-4f17-92c2-9cd99209213d.png)

The processor is automatically created and the description can be printed via the **/help** command.

![image](https://user-images.githubusercontent.com/837413/230506021-bb064770-fa34-4045-9a6c-c406b5d82b65.png)


