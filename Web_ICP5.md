# ToDo List Integrated with a Countdown Timer and Clock


## Description
In this lesson, I learned the basics of using Angular CLI. In particular, I created an app that has clock, countdown timer, and to do list. 
My idea was inspired by existing plugin called Momentum, and I wanted to created something useful and free for personal usage, since some features of Momentum are paid(countdown for example). 

I also hosted the website on Firebase and here is the link: https://todotimer-82bf0.firebaseapp.com/

I am really new to angular, so in achieving my goal I used a combination of many online articles in order to learn how to make a website using angular. 
I also used some code that I found online to save some time, like the conversion of Date.now to Days, hours, minutes, and seconds. 

In the next section of this wiki, I will describe the actual implementation details.

## Screenshots and Explanation 
The first screenshot is about the starting user interface as well as html code for the countdown timer.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP5/Screenshots/1-1.PNG)

The next screenshot is about html code for the TODO list as well as the user interface for the countdown timer.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP5/Screenshots/1-2.PNG)

After that, I would like to demonstrate AppComponent, which is in my opinion is like java main class.You may also see the interface for the ToDo list.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP5/Screenshots/1-3.PNG)

The next one also demonstrates typescript code for the current time and methods for the todo list.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP5/Screenshots/1-4.PNG)

After that, let me show you the actual countdown timer javascript code:
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP5/Screenshots/1-5.PNG)

And the next code, which I took inspiration from https://code.tutsplus.com/series/creating-a-blogging-app-using-angular-mongodb--cms-1249 , is basically a fake api class that will let me talk to the database when it is installed. Right now it only mimics it using the list to store the todo items. After refreshing the page they disappear as we need a persistent data storage.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP5/Screenshots/1-6.PNG)

And this one just shows the last part of a fake api caller: 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP5/Screenshots/1-7.PNG)

And the last screenshot is something I am proud about, my first angular app that hosted on a public webpage using firebase! I have deployed the website on tomcat with java servlets, but the deployment to the firebase was a lot easier and smoother. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP5/Screenshots/1-8.PNG)

## Important code snippets

The following is how I used datepicker:

`<input class="form-control"`

             `a2e-datetimepicker`

             `[(ngModel)]="dateTo"`

             `[options]="a2eOptions"`

             `(onClick)="addTimer()"`

      `/>`


`  addTimer(){`

    `this.hideText = true;`

    `interval(100).pipe(map((x) => {`

      `this.diff = Math.floor((this.dateTo - new Date().getTime()) / 1000);`

    `})).subscribe((x) => {`

      `if (this.getDays(this.diff) < 0){`

        `this.days = 0 + ' days';`

        `this.hours = 0 + ' hours';`

        `this.minutes = 0 + ' minutes';`

        `this.seconds = 0 + ' seconds';`

      `}`

      `else {`

        `this.days = this.getDays(this.diff) + ' days';`

        `this.hours = this.getHours(this.diff) + ' hours';`

        `this.minutes = this.getMinutes(this.diff) + ' minutes';`

        `this.seconds = this.getSeconds(this.diff) + ' seconds';`

      `}`

    `});`

  `}`

The next code shows how I used Injectable for fake api caller: 

`@Injectable({`

  `providedIn: 'root'`

`})`

`export class DataService {`

  `id = 0;`

  `items: Item[] = [];`

  `// A service to mimic a real application with database and REST api calls`

  `constructor() {`

  `}`

  `// adding and item`

  `addItem(item: Item): DataService {`

    `if (!item.id) {`

      `item.id = ++this.id;`

    `}`

    `this.items.push(item);`

    `return this;`

  `}`

### I am really sorry for my code snippets, I don't know how to provide them for TypeScript. 

## Learnings and Issues with the lesson

As I mentioned prior, I am really new to angular. I have some web development experience, but never had any experience with angular. 
So, honestly, everything about TypeScript was new to me. I learned how to make services, components, how to import things with Node Package Manager, how to update variables on the page(data binding), how to use third party apps like DateTime picker, and a lot more. 

I had encountered some problems. FIrst of all, I did not know how to create the project. I follow my intuition, and create angular cli project with Web Storm. After that, I had to google how to start the project, but the answer was simple, right click on package.json and show npm scripts. After that, I double clicked start and that was it. 

My next issue was to find what files I actually write in. The main index.html file was almost empty, but I certainly did see the welcoming messages from Angular.Cli, so I knew that had to come from somewhere. I discovered app folder, and inside I found another html. I knew that was what I needed! I also discovered some files with .ts extension, and after thinking realized - that what they call TYPESCRIPT! I found two type, one had spec in it. Quickly realized that was for testing, I started working with other .ts files. And the above certainly was the hardest part, everything else is pretty easy, except for learning how Injectable works. 

After my project was done, I decided to deploy it to firebase. I struggled 10 minutes before achieving what I wanted to see. For that, of course, I had to built a deployment build.

Anyway, I learned a lot in this lesson and hope I will learn even more in the next ones.

