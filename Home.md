#EnemAmigo - STYLESHEET

<a name="summary1"></a>
<a name="summary2"></a>
<a name="summary3"></a>
<a name="summary4"></a>
<a name="summary5"></a>
<a name="summary6"></a>
<a name="summary7"></a>

### DEFAULT STYLE PROGRAMMING
### SUMMARY
1. [Class, Functions and Variables Declarations](#head1)<br />
2. [Indent Style, braces and operators](#head2)<br />
3. [Methods](#head3)<br />
4. [Routes](#head4)<br />
5. [Header Style](#head5)<br />
6. [Comments](#head6)<br />
7. [Exceptions](#head7)<br />
8. [Good habits](#head8)<br />



<a name="head1"></a>
## 1. Class, Functions and Variables Declarations:
###### [Summary](#summary1)

For declaration:
### 1.1. UpperCamelCase: this change the first letter should be upper case obligatorily, normally used in the statements:
* Class name
* Name Of Enums
* Name Interfaces

#### Wrong
```ruby
class Company_denunciation < ActiveRecord::Base
end
```
```ruby
class notification < ActiveRecord::Base
end
```
```ruby
class topic < ActiveRecord::Base
end
```

#### Right
```ruby
class CompanyDenunciation < ActiveRecord::Base
end
```
```ruby
class Notification < ActiveRecord::Base
end
```
```ruby
class Topic < ActiveRecord::Base
end
```
### 1.2. Snake Case: Since this is the difference that with snake case letters, and is used in the statements:
Attributes
#### Wrong
```ruby
has_many :activeBattles
has_many :passiveBattles
has_many :wonBattles
```

#### Right
```ruby
has_many :active_battles
has_many :passive_battles
has_many :won_battles
```

### 1.3. There should always be a line break after the class and method declaration, and before the end of the class and method (the last end).

#### Wrong
```ruby
class CommentsController < ApplicationController
  before_action :authenticate_user
  before_action :verify_user_permission, only: [:destroy, :edit]

  def new
    @comment = Comment.new
  end

  def create
    @comment = Comment.new(comment_params)
    @comment.user_id = current_user.id
    @comment.post_id = params[:post_id]
    if @comment.save
      flash[:success] = "Seu comentário foi criado com sucesso"
      redirect_to Topic.find(session[:topic_id])
    else
      redirect_to new_post_comment_path(params[:post_id])
    end
  end

  def edit
    @comment = Comment.find(params[:comment_id])
  end

  private

  def comment_params
    params.require(:comment).permit(:content)
  end
end
```

#### Right
```ruby
class CommentsController < ApplicationController

  before_action :authenticate_user
  before_action :verify_user_permission, only: [:destroy, :edit]

  def new
    
     @comment = Comment.new
  
  end

  def create
    
    @comment = Comment.new(comment_params)
    @comment.user_id = current_user.id
    @comment.post_id = params[:post_id]
    if @comment.save
      flash[:success] = "Seu comentário foi criado com sucesso"
      redirect_to Topic.find(session[:topic_id])
    else
      redirect_to new_post_comment_path(params[:post_id])
    end
  
  end

  def edit
    
    @comment = Comment.find(params[:comment_id])
  
  end

  private

  def comment_params
    
    params.require(:comment).permit(:content)
  
  end

end
```
### 1.4. Never abbreviate the names, they help to know what’s happening in the code, even when the name become large.
#### Wrong
```ruby
@battle_ans
@pending_bat
```
#### Right
```ruby
@battle_answer_notification
@pending_battles
```
### 1.5. There’s no case to use variables like ‘i’ or ‘j’. All variables must have an association to its context, like the following example (using an each-do):

#### Wrong
```ruby
  def read
    
    render :nothing => true
    @notifications = current_user.notifications.where(visualized: false)
    @notifications.each do |i|
       i.update_attribute(:visualized, true)
    end
  
   end
```

#### Right
```ruby
  def read
    
    render :nothing => true
    @notifications = current_user.notifications.where(visualized: false)
    @notifications.each do |notification|
       notification.update_attribute(:visualized, true)
    end
  
  end
```
### 1.6. There should always be a space before and after the inheritance. 
#### Wrong
```ruby
CreateUsers<ActiveRecord::Migration
```

#### Right
```ruby
CreateUsers < ActiveRecord::Migration
```
<a name="head2"></a>
## 2. Indent Style, braces and operators:
###### [Summary](#summary2)

* The use of braces in ruby is optional, but in this project we will use only on parameters. In operators, all of then ‘(‘,')' , ‘{‘, '}', ‘[‘, ']' don’t use space before and after the parameter and  ‘=’, ‘<’, '>', ‘-’, ‘+’, ‘*’, ‘/’ use space before and after.

#### Wrong
```ruby
def update
    @vote = Vote.new(vote_params)
    @vote.question_id=params[:question_id]
    @vote.option_id=params[:vote][:option_id]
    @votes.each{
      |vote|
      vote.description=nil
    }
    if @vote.save
      redirect_to "/questions/#{@vote.question_id}/results" 
    end 

end
```
#### Right
```ruby
def update
    @vote = Vote.new(vote_params)
    @vote.question_id = params[:question_id]
    @vote.option_id = params[:vote][:option_id]
    @votes.each do |vote|
      vote.description = nil
    end
    if @vote.save
      redirect_to "/questions/#{@vote.question_id}/results" 
    end 

end
```
* To better read and understand the code, the use of two spaces for instructions that are related will be adopted as the standard of indentation. Each line will have a limit of 120 characters to be used.
#### Wrong
```ruby

class SessionsController < ApplicationController

  def create
    user = User.find_by(email: params[:session][:email].downcase)
    if user && user.authenticate(params[:session][:password])
      log_in user
      redirect_to root_path
      flash[:success] = "Logado com sucesso!"
    else
      flash.now[:danger] = 'Combinação inválida de e-mail/senha. Tente realizar o login novamente ou faça a recuperação de senha via e-mail'
      render 'new'
    end
  end

end
```

#### Right
```ruby
class SessionsController < ApplicationController

  def create
    user = User.find_by(email: params[:session][:email].downcase)
    if user && user.authenticate(params[:session][:password])
      log_in user
      redirect_to root_path
      flash[:success] = "Logado com sucesso!"
    else
      flash.now[:danger] = 'Combinação inválida de e-mail/senha.' + 
                           'Tente realizar o login novamente ou faça a recuperação de senha via e-mail'
      render 'new'
    end
  end

end
```


<a name="head3"></a>
## 3. Methods:
###### [Summary](#summary3)

* Methods must be written in Snake Case all in lower case.<br />
#### Wrong
```ruby
 def rateComment
 def Rate_Comment
 def RateComment
```

#### Right
```ruby
 def rate_comment
```

<a name="head4"></a>
## 4. Routes:
###### [Summary](#summary4)

* Types of routes must stay together, and ordered by name.
#### Wrong
```ruby
#questions
  get 'questions/humans' => 'questions#humans'
  get 'questions/recommended' => 'questions#recommended'
  post 'questions/upload_questions'
  get 'questions/languages' => 'questions#languages'
  get 'questions/math' => 'questions#math'
  post 'questions/upload_candidates_data'
  get 'questions/upload' => 'questions#new'
  get 'questions/nature' => 'questions#nature'
```

#### Right
```ruby
#questions
  get 'questions/humans' => 'questions#humans'
  get 'questions/languages' => 'questions#languages'
  get 'questions/math' => 'questions#math'
  get 'questions/nature' => 'questions#nature'
  get 'questions/recommended' => 'questions#recommended'
  get 'questions/upload' => 'questions#new'
  post 'questions/upload_questions'
  post 'questions/upload_candidates_data'
```

<a name="head5"></a>
## 5. Header Style:
###### [Summary](#summary5)

* There should always be the filename;
* There should always be the purpose of this file;
* There should always be the project name;
* There should always be the college name.

* Class Header
#### Wrong
```ruby
# Class:        comments_controller.rb.
# Objective:    This class is designed to control the actions of comments within the Enem Amigo.
# Project name: Enem Amigo.
# University:   FGA - Universidade de Brasíilia UnB.
```
#### Right
```ruby
# Class: comments_controller.rb.
# Purpose: This class is designed to control the actions of comments within the Enem Amigo.
# Enem Amigo.
# FGA - Universidade de Brasíilia UnB.
```

* Method Header
#### Wrong
```ruby
#Name:                  index
#Description:           This method checks all medals a user doesn't have to display in the view.
#Parameters and return: nothing and returns a object
```

#### Right
```ruby
# Name: index
# Objective: This method checks all medals a user doesn't have to display in the view.
# Parameters:
# Return: Medals a user doesn't have
```

<a name="head6"></a>
## 6. Comments:
###### [Summary](#summary6)

* Comments only in English and must be started in lower case 
* Quick comments must use  a simple ‘#’ (just for comments in a single line).

#### Wrong
```ruby
   =begin
     count how many online users in the system.
   =end
```

#### Right
```ruby
# count how many online users in the system.
```
* Those comments that are bigger than a single line must use '=begin' to start and '=end' to finish. 
* The lines that begin and end the comments should not have a comments at it, and the content of comment must have an tabulation regarding the ‘=begin’ and ‘=end’
#### Wrong
```ruby
   # A collaborative work for discipline Programming Techniques of
   # the University of Brasilia. The the project license is AGPL v3
   # Read.
```
#### Right
```ruby
=begin
   A collaborative work for discipline Programming Techniques of
   the University of Brasilia. The the project license is AGPL v3
   Read.
=end
```


<a name="head7"></a>
## 7. Exceptions:
###### [Summary](#summary7)

* Exception handling is used to prevent possible errors that may appear on the user's face. Exceptions in this project if its implementation is necessary, will be implemented in the same way as in ruby on rails using: begin, end and rescue.

#### Right
```ruby
def create
  @comment = Comment.new(comment_params)

  begin
    @comment.user_id = current_user.id
    @comment.post_id = params[:post_id]
    flash[:success] = t(:created_comment)

  rescue => e
    logger.error "comments_controller::create => exception #{e.class.name} : #{e.message}"
    flash[:error] = "#{I18n.translate('comment.comment_create_failed')}<br/>Detailed error: #{e.message}"
    ExceptionNotifier.deliver_exception_notification(e, self, request)
  end

end
```

<a name="head8"></a>
## 8. Good habits:
###### [Summary](#summary8)

* Every variable must be initialized and they should be declared when they will be used
#### Right
```ruby
count_user = 0
```
* Every if statement must have an additional else statement
#### Wrong
```ruby
    if @battle.save
      new_battle_notification(@battle)
      flash[:success] = "Convite enviado com sucesso!"
      redirect_to battles_path
    end
```
#### Right
```ruby
	if @battle.save
      new_battle_notification(@battle)

      flash[:success] = "Convite enviado com sucesso!"
      redirect_to battles_path
    else
      flash[:danger] = "Usuário não encontrado"
      render 'new'
    end
```


