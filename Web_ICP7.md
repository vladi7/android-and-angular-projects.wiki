# Library Management System

## Description
In this ICP, we had a chance to develop very small functionality for the given MEAN stack application. MEAN stands for MongoDB(database), Express.js(used to simplify server configuration), Angular(our front end), and Node.js(the actual server). During this lesson, we could observe every part of this stack, but only made changes to express code and to angular code. For our exam project, we used a slightly different kind of stack, and people on internet call it FAN(which stands for Firebase, Angular, Node.js). We still used express.js to write the back end, but it is hosted as it is said serverless, which is in fact many servers decide which one can serve the request faster. Anyway, more on that in our exam project paper, let me get to the main point of this class: MEAN stack application. 

## Screenshots and Explanation
The first screenshot includes the express.js code as well as the UI for the system. In the express code, you may see the handling for the api requests:

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP7/Screenshots/1-1.PNG)

The second screenshot is for the html code of the edit page. I copied the page from the create page and just added the default value with ngmodel. Also, you may see the ui before I save the changes: 
 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP7/Screenshots/1-2.PNG)

The third screenshot is the last part of edit page html code as well as UI after the update of the data with edit page:

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP7/Screenshots/1-3.PNG)

The next screenshot is to demonstrate the api service. I did not make any functional changes, however, I did use it to test because my requests would not go through. After I changed the book.js everything worked. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP7/Screenshots/1-4.PNG)

The next one is about the header that I created in the previous icp that I decided to utilize in this one as well. That is especially useful when using on a cellphone since it collapses and makes it really useful.  

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP7/Screenshots/1-5.PNG)


## Important Code Snippets

I did not have to add much code. To send the update and delete requests I used the following code: 

      //request to router to update the database entry with the new entry by id
      router.put('/:id', function(req, res, next) {
        Book.findByIdAndUpdate(req.params.id, req.body, function (err, post) {
          if (err) return next(err);
          res.json(post);
        });
      });
      //request to router to delete the database entry by id
      router.delete('/:id', function(req, res, next) {
        Book.deleteOne({_id: req.params.id}, function (err, post) {
          if (err) return next(err);
          res.json(post);
        });
      });

And this is how I get the default value in edit form(just one of the all):

      <input matInput placeholder="ISBN" formControlName="isbn"
                   [errorStateMatcher]="matcher" [(ngModel)]="book.isbn">

I also added buttons in the table for each record to be able to delete and edit them straight from the table. 

                      <td mat-cell *matCellDef="let element"> {{element.updated_date| date: 'dd/MM/yyyy'}} &nbsp;  <a class="btn btn-info" 
              [routerLink]="['/book-edit', element._id]">Edit Book Info </a> &nbsp;<a class="btn btn-danger" 
                (click)="deleteBook(element._id)">Delete Book</a></td>

And the following is how I submit the form and navigate to the details(copied and changed a little bit from book create):

        //method to submit the form
        onFormSubmit(form: NgForm) {
          this.api.updateBook(this.id, form)
            .subscribe(res => {
              const id = res['_id'];
              this.routerInject.navigate(['/book-details', id]);
            });
        }   

## Learnings and Issues with the Lesson
The biggest issue that I encountered in this ICP was figuring out that I also have to edit routes/book.js. I spent at least 2 hours finding this out. I even installed postman that I used for work before to check whether I can hit the API's endpoints. The solution of the issue was pretty simple and I showed that in the screenshot section.
I learned a lot in this class. I learned how to install and run MEAN application. I did have mongodb installed for my work as I am using it for my research application that is written in java and using tomcat servlet. I did notice the difference in performance, especially during the start of the application. With tomcat, I have around 600 records, and it is not noticeable when they load even in the beginning.
However, with MEAN stack, it is very noticeable in the beginning but then it does take less time. 

I believe I accomplished many things in this lesson, and hope I don't write too much text in these wikis. 


