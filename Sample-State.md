## Initial Sample State:
- [ ] To be completed...
```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "isaacstein",
        authoredQuestionIds: [1,2],
        authoredAnswerIds: [],
        authoredCommentIds: [],
      },
      2: {
        id: 2,
        username: "allthewayne",
        authoredQuestionIds: [3],
        authoredAnswerIds: [],
        authoredCommentIds: [1],
      },
      3: {
        id: 3,
        username: "jayjames",
        authoredQuestionIds: [4,5],
        authoredAnswerIds: [1],
        authoredCommentIds: [],
      }
    },
    questions: {
      1: {
        id: 1,
        title: "What's the best strategy for becoming a Leet-codeist?",
        body: "I want to improve my skills in coding algorithms.",
        topicId: 1,
        askerId: 1,        
      },
      2: {
        id: 2,
        username: "What was your experience like at App Academy?  Did you end up finding a job?",
        body: "I currently attend App Academy and am curious to know other people's experience and how AA has changed their life.",
        topicId: 2,
        askerId: 1,
      },
      3: {
        id: 3,
        username: "What are some of the best tech companies to work for?",
        body: "In terms of: culture, room for growth, salary, perks, etc.",
        topicId: 3,
        askerId: 2,
      },
      4: {
        id: 4,
        username: "What programming languages are important to know?",
        body: "I'm currently learning Ruby and Javascript and am wondering if there are any other languages I should learn (python, C, etc,).",
        topicId: 1,
        askerId: 3,
      },
      5: {
        id: 5,
        username: "What are useful websites/applications for finance?",
        body: "I'm looking for tools for investing and managing my finances.",
        topicId: 4,
        askerId: 3,
      }
    },
    answers: {
      1: {
        id: 1,
        questionId: 1,
        body: "Practice makes perfect. To get good at Leet code, you should start working on the easy ones until you are prepared for the medium and hard questions.  Overtime, you will become familiar with your high level and low level strategies for solving algorithmic coding problems.",
        responderId: 3,        
      }
    },
    comments: {
      1: {
        id: 1,
        answerId: 1,
        body: "I have found that with more practice, I have become a lot better at solving the more complex LeetCode problems."
        commenterId: 2,        
      }
    },
    topics: {
      1: {
        id: 1,
        name: "coding"      
      },
      2: {
        id: 2,
        name: "bootcamp"      
      },
      3: {
        id: 3,
        name: "career"      
      },
      4: {
        id: 4,
        name: "finance"      
      },
    },
    ui: {
    loading: true/false
    },
    errors: {
    login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 3 }
} 