> 📜 Awful things happen to wizards who meddle with time 📜 - Hermione

1. I recently found a bug in the sun-cal project, where the dates are not being calculated correctly. I made a test for it that detects the issue. The problem that I have now, is that there are changes in the main branch and our workflow involves using rebase. So, no merges are allowed. My branch is `assignments/rebase/easy`.

2. I need to make a pull request about moon transit calculation to my boss but he always gets angry when I submit one with more than 2 commits. My branch has to many. He says that soo many commits creates too much noise on the history. My branch is `assignments/rebase/too-many`

3. I was working with one of my colleague in branch `assignments/rebase/working-mess` and we seem to have to merge multiple branches into our feature branch. We have something like this: 

```
                  +-+              
                  +-+              
                   |               
                   |               
                   |               
                  +-+              
                  +-+              
                 /- -\             
               /-     -\           
             /-         -\         
           --+           +--       
           +-+           +-+       
            |             |        
            |             |        
            |             |        
           +-+           +-+       
 FEATURE-A +-+-\         +-+       
                -\        |        
                  --\     |        
                     -\   |        
                       --+-+       
                         +-+       
                          |        
                          |        
                          |        
                         +-+       
                         +-+       
                          |        
                          |        
                          |        
                         +-+       
                         +-+ MASTER
```
   We need to make a proper feature branch with only a couple of commits. We know we need to use rebase but we cant figure out how to use it. 

### Me, after today...

![git-rebase-meme](https://github.com/ajorquera/git-workshop/blob/master/assets/imgs/rebase-meme.jpg)