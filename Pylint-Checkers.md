#Pylint Checker note

## The purpose of checkers in Pylint.  
* Checkers check through the code and store errors as message objects.

## How checkers are used in PyTA.  
* When a user call *python_ta.check_all()* to check a piece of code, linter in method *_check()* will load the default checkers as well as PyTA's custom checkers. Checker methods in checker will then be called to detect errors and store error messages.

##Explain how a checker's methods are called, and why they're named `visit_*`.  

There are several types of checker, but Pylint mainly uses AST checkers. An AST checker is a visitor, and should implement visit_<lowered class name> or leave_<lowered class name> methods for the nodes it’s interested in.

A checker's methods are called in the following order:  

In pylint/lint.py call *linter.load_plugin_modules()* ->   
calls *module.register()* ->    
calls *linter.register_checker(CheckerName(linter))* in pylint/lint.py ->  
calls *self.msgs_store.register_messages(checker)* in pylint/util, where self.msgs_store = MessagesStore() ->  
message objects get stored in *self.msgs_store._messages* ->  
*check()* in pylint/lint.py calls *_do_checks()* if config.jobs == 1 ->  
*_do_checks()* calls *walker.add_checker(checker)* where *walker = utils.PyLintASTWalker(self)*  

* In pylint/utils.py, method add_checker() of class PyLintASTWalker collects visit methods. Checker methods are named visit_* because in line 954 of pylint/util.py, there is an if statement that makes sure only methods that start with 'visit_' are added.  

    if member.startswith('visit_'):

 

* Explain *all* of the boilerplate that goes into writing your own custom checker.  

> The components of a checker:
* a name. The name is being used for generating a special configuration section of the checker, in case in has provided options.
* a priority that needs to be lower than 0. The checkers are ordered by the priority, from the most negative to the most positive. If priority >= 0, *register_checker()* wouldn't run.
* a message dictionary. Each checker is being used for finding problems in your code, the problems being displayed to the user through messages. The message dictionary should specify what messages the said checker is going to emit. It has the following format:
msgs = {'message-id': ('displayed-message', 'message-symbol', 'message-help')}
The message id should be a 5-digits number, prefixed with a message category. There are multiple message categories, these being C, W, E, F, R, standing for Convention, Warning, Error, Fatal and Refactoring. The rest of the 5 digits should not conflict with existing checkers and they should be consistent across the checker. For instance, the first two digits should not be different across the checker.
The displayed message is used for displaying the message to the user, once it is emitted. The message symbol is an alias of the message id and it can be used wherever the message id can be used. The message help is used when calling pylint --help-msg.  
* an options list (optional).


##How an error detected by a checker is stored?

When visit method is called, the decorator *check_messages()* in pylint.checkers.utils.py adds the message symbol string to attribute *checks_msgs* of the visit method (The attribute *checks_msgs* is then used by method *_is_method_enabled()* of class *PyLintASTWalker(object)*, which is used by other methods to check if the checker's method is enabled).  
In the following example, the message symbol 'assigning_to_self' is passed into *check_messages()* as a parameter. The function *store_messages()* then adds 'assigning_to_self' to checks_msgs of *visit_assign()* and returns *visit_assign()*. If an error is detected in *visit_assign()*, add_message stores the message as a Message object to the reporter by calling self.reporter.handle_message(Message()) in the end. The method add_message() is inherited from class *MessagesHandlerMixIn(object)* in pylint/utils.py.

Example:  

    from pylint.checkers.utils import check_messages  
        @check_messages('assigning_to_self')  
        def visit_assign(self, node):  
            target = node.targets[0]  
            if isinstance(target, astroid.AssignName) and target.name == 'self':  
                args = node.lineno  
                self.add_message('assigning_to_self', node=node, args=args)    

The example above is equivalent to:

    def check_messages('assigning_to_self'):
        """decorator to store messages that are handled by a checker method"""
    
        def store_messages(visit_assign(self, node)):
            visit_assign.checks_msgs = 'assigning_to_self'
            return visit_assign()
        return store_messages  




Issues:
There are some typos and inconsistency in naming style in PyTA checker files.
