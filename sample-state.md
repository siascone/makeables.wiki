```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'builds2live',
            },
            2: {
                id: 1,
                username: 'lives2build',
            },
        },
        projects: {
            1: {
                id: 1,
                title: 'Night Stand'
                subTitle:
                instructions: 'etc........'
                userId: 1,
                projectTypeId: 1,
            },
            2: {
                id: 2,
                title: 'Toolbox Synth'
                subTitle: 'More than just noise'
                instructions: 'etc...............'
                userId: 1,
                projectTypeId: 4,

            },
        }
        replies: {
            1: {
                id: 1,
                userId: 4,
                projectId: 1,
                replyTypeId: 1,
                body: 'This was a great project, thank you!',
            },
            3: {
                id: 3,
                userId: 1,
                projectId: 1,
                replyTypeId: 3,
                body: 'Glad to hear it',
            },
        }
        projectLikes: {
            1: {
                userId: 5
                projectId: 2
            },
            2: {
                userId: 2
                projectId: 2
            },
            3: {
                userId: 7
                projectId: 1
            },
        }
        replyLikes: {
            1: {
                userId: 10
                replyId:2
            },
            2: {
                userId: 23
                replyId:5
            },
            3: {
                userId: 14 
                replyId:1
            },
        }
        featuredProjects: {
            1: {
                projectId: 2
            },
            2: {
                projectId: 1
            },
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        projectForm: ["Title cannot be blank"],
        projectForm: ["Instructions cannot be blank"],
        replyFort: ["Body cannot be blank"],
    },
    session: { currentUserID: 4 } 
}