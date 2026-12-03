## Decision Rationales

- Socket.io vs REST for messaging
    - Socket io provides a two way connection
    - REST does not support client of changes notification natively
    - Real-time updates matter more than guaranteed delivery, so an occasional dropped message is acceptable
- how serverside file upload pipeline works
    - Extract media from request
        - Using Multer: middleware for handling multipart/form-data (format used to upload files)
        - Filter by mime type
    - Resize & convert image for space
        - Using Sharp: image processing library image processing
        - resize image & convert to webp
    - Upload to Supabase
- how my pagination works
    - Request /posts from server
    - Set query params for cursor (postId) and limit (num posts to retrieve)
    - Then Prisma handles pagination natively given the above
- hasLiked jerry rig how does it work. why not use queryRaw?
    - Workaround for lack of conditional logic in Prisma queries
    - User requests posts -> for each post -> Post likers -> if includes User Id, select current userId in likers, else select none -> format returned prisma data into hasLiked
    - QueryRaw tradeoffs
        - post fetching combines cursor pagination, follow filters, counts and relations. Raw SQL would mean losing Prisma-derived types and hand-writing result types and mapping for one boolean
- infinite fetch loop
    - Observer is created with an empty list, so the sentinel is visible and it fires fetchNextPosts immediately
    - fetchNextPosts updates state in usePosts, which re-renders and creates a new fetchNextPosts
    - The new function changes the useEffect dependency in Scrollable, so the observer is torn down and recreated
    - The new observer fires immediately again because the sentinel is still visible
    - Loop
    - Future: tanstack deduping

## Learning Outcomes

- Interaction
    - Testing on an actual mobile device! (broadcasting server & client through my WiFi signal)

- Backend
    - Open connections with sockets for realtime messaging
    - Pagination: Implement cursor based pagination for retrieving posts
    - Prisma CASE Statement: Prisma doesn't support CASE statement so I jerry rigged one to implement a hasLiked field for posts
    - Storing files (post media, profile pictures) remotely on supabase
    - Running scripts on server startup (seeding public chats, guest account)
    - CORS limiting which clients can make server requests

- Frontend
    - Executing code on scrolling to bottom on component
    - Learning sentinel pattern with IntersectionObserver API for infinite scrolling
    - Revisiting how stacking contexts work
    - Implementing API handler to handle boilerplate isLoading and error catching on API request
    - Implementing elegant responsive designs (layouts that shift on screen breakpoints vs mobile -> render this, desktop -> render that)

### Retrospective aka yapping

This project solidifies my decision to become a web developer. This site design went through 5+ iterations before I settled on a theme. This was truly a labor of love. I am really really proud of my site styling and of the UserInfo grid styling (Desktop/Mobile same components but changing grid values). On the server, I'm really glad I got real-time messaging and pagination to work as well. I hope fellow chiikawa enjoyers can appreciate it as well.

## Big Bug Documentation

1. Requesting new posts continuously on PostFeed
    - Root Cause:
        - Scrollable mounts with intersection observer and an empty list
        - Sentinel is immediately visible in viewport due to empty list which triggers fetchNextPosts
        - fetchNextPosts updates states in usePosts
        - PostFeed and Scrollable is rerendered due to state change in usePosts
        - Rerender recreates instance of fetchNextPosts passed to Scrollable as onScrollToBottom
        - Scrollable's useEffect has [onScrollToBottom] dependency. Recreating fetchNextPosts triggers intersection observer cleanup and recreation
        - Recreated intersection observer fires immediately again due to empty list
        - Repeat
    - Solution:
        - Make onReachBottom function stable
        - Stop observer from recreating by removing dependency from useEffect
        - Disable API call in fetchNextPosts when loading posts
            - useRef for synchronous loading value
2. Node 20+ no longer supports named imports from CommonJS modules causing previously working builds to fail
    - Took a very long time to figure out WHY previous working builds were suddenly failing... Yikes
