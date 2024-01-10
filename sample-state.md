```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: 'Lebron',
        lastName: 'James',
        headline: 'Professional Basketball Player',
        location: 'Los Angeles, CA, United States',
        summary: 'Striving for greatness on and off the court.'
      },
      2: {
        id: 2,
        firstName: 'Michael',
        lastName: 'Johnson',
        headline: "Software Engineer at Google",
        location: 'San Francisco, CA, United States',
        summary: 'Driving product excellence and user satisfaction in the tech industry.'
      },
    },
    experiences: {
      1: {
        id: 1,
        user_id: 1,
        title: 'Professional Basketball Player',
        employmentType: 'full-time',
        company: 'Los Angeles Lakers',
        location: 'Los Angeles, CA, United States',
        startDate: 'July 2018',
        endDate: null, // present
        industry: 'Sports',
        headline: 'Striving for greatness on and off the court',
        description: 'Leading the Los Angeles Lakers to victory and setting records',
      },
      2: {
        id: 2,
        user_id: 2,
        title: 'Software Engineer',
        employmentType: 'full-time',
        company: 'Google',
        location: 'San Francisco, CA, United States',
        startDate: 'Apri1 2021',
        endDate: null,
        industry: 'Technology',
        headline: 'Software Engineer at Google',
        description: 'Contributing to the development of cutting-edge software products and services.'
      }
    },
    education: {
      1: {
        id: 1,
        user_id: 1,
        school: 'St. Vincent-St. Mary High School',
        degree: 'High School Diploma',
        field: 'Basketball',
        startYear: 1999,
        endYear: 2003,
        grade: null,
        activities: "Varsity Basketball Team",
        description: "Showcasirng talent and potential on the high school basketball court.",
      },
      2: {
        id: 2,
        user_id: 2,
        school: 'New York University',
        degree: 'Master of Science in Computer Science',
        field: 'Computer Science',
        startYear: 2015,
        endYear: 2017,
        grade: 3.8,
        activities: null,
        description: 'Advanced studies in computer science with a focus on software engineering',
      }
    },
    connections: {
      1: {
        id: 1,
        connectorId: 1,
        connectedId: 2,
        accepted: true
      },
      2: {
        id: 2,
        connectorId: 2,
        connectedId: 16,
        accepted: false
      }
    },
    posts: {
      1: {
        id: 1,
        body: 'Another great win for the Lakers! Teamwork makes the dream work. #StriveForGreatness',,
        user_id: 1
      },
      2: {
        id: 2,
        body: 'Exciting projects in the pipeline at Google! Stay tuned for amazing innovations.',
        user_id: 2
      },
    },
    comments: {
      1: {
        id: 1,
        body: "Always stay focused, work hard, and believe in yourself.",
        user_id: 2,
        post_id: 1,
        parent_comment_id: null
      },
      2: {
        id: 2,
        body: 'Stay tuned for the big reveal!',
        user_id: 2,
        post_id: 15,
        parent_comment_id: 1
      },
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        likedUserId: 3,
        likeType: 'post'
      },
      2: {
        id: 2,
        userId: 2,
        likedUsuerId: 2,
        likeType: 'comment'
      },
      3: {
        id: 3,
        userId: 20,
        likedUsuerId: 3,
        likeType: 'comment'
      }
    }
  },
  session: {
    currentUser: 1
  }, 
  ui: {
    modal: "createPost" 
  },
  errors: {
    login: ["No account was found associated with this email. Please try again."],
    experiences: ["Please enter your title."],
    education: ["Please enter a school name."],
  }
}
```