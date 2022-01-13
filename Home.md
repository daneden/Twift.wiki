# Types

  - [OAuthHelper](./OAuthHelper)
  - [HTTPMethod](./HTTPMethod)
  - [TwiftError](./TwiftError)
  - [Tweet.ReplyAudience](./Tweet_ReplyAudience)
  - [Tweet.ReferencedTweet.ReferenceType](./Tweet_ReferencedTweet_ReferenceType)
  - [Tweet.Fields](./Tweet_Fields)
  - [Tweet.Expansions](./Tweet_Expansions)
  - [User.Withheld.Scope](./User_Withheld_Scope)
  - [User.Fields](./User_Fields)
  - [User.Expansions](./User_Expansions)
  - [TwitterAPIData](./TwitterAPIData)
  - [TwitterAPIDataAndIncludes](./TwitterAPIDataAndIncludes)
  - [TwitterAPIDataIncludesAndMeta](./TwitterAPIDataIncludesAndMeta)
  - [Meta](./Meta)
  - [TwitterAPIError](./TwitterAPIError)
  - [Tweet](./Tweet)
  - [Tweet.WithheldInformation](./Tweet_WithheldInformation)
  - [Tweet.Attachments](./Tweet_Attachments)
  - [Tweet.Entities](./Tweet_Entities)
  - [Tweet.AnnotationEntity](./Tweet_AnnotationEntity)
  - [Tweet.TagEntity](./Tweet_TagEntity)
  - [Tweet.URLEntity](./Tweet_URLEntity)
  - [Tweet.Geo](./Tweet_Geo)
  - [Tweet.NonPublicMetrics](./Tweet_NonPublicMetrics)
  - [Tweet.OrganicMetrics](./Tweet_OrganicMetrics)
  - [Tweet.PromotedMetrics](./Tweet_PromotedMetrics)
  - [Tweet.PublicMetrics](./Tweet_PublicMetrics)
  - [Tweet.ReferencedTweet](./Tweet_ReferencedTweet)
  - [OAuthToken](./OAuthToken)
  - [User](./User)
  - [User.Includes](./User_Includes)
  - [User.UserProfileMetrics](./User_UserProfileMetrics)
  - [User.Withheld](./User_Withheld)
  - [User.Entities](./User_Entities)
  - [User.DescriptionEntity](./User_DescriptionEntity)
  - [User.HashtagEntityDetails](./User_HashtagEntityDetails)
  - [User.MentionEntityDetails](./User_MentionEntityDetails)
  - [User.CashtagEntityDetails](./User_CashtagEntityDetails)
  - [User.URLEntity](./User_URLEntity)
  - [User.URLEntityDetails](./User_URLEntityDetails)

# Global Typealiases

  - [RequestAuthenticationCompletion](./RequestAuthenticationCompletion)

# Global Functions

  - [getUser(\_:​userFields:​tweetFields:​)](./getUser\(__userFields_tweetFields_\)):
    Equivalent to `GET /2/users/:id`.
    Returns a variety of information about a single user specified by the requested ID.
  - [getUserBy(username:​userFields:​tweetFields:​)](./getUserBy\(username_userFields_tweetFields_\)):
    Equivalent to `GET /2/users/by/username/:username`.
    Returns a variety of information about a single user specified by the requested username.
  - [getMe(userFields:​tweetFields:​)](./getMe\(userFields_tweetFields_\)):
    Equivalent to `GET /2/users/me`.
    Returns a variety of information about the currently-authenticated user
  - [getUsers(\_:​userFields:​tweetFields:​)](./getUsers\(__userFields_tweetFields_\)):
    Equivalent to `GET /2/users`.
    Returns a variety of information about one or more users specified by the requested IDs.
  - [getUsersBy(usernames:​userFields:​tweetFields:​)](./getUsersBy\(usernames_userFields_tweetFields_\)):
    Equivalent to `GET /2/users/by`.
    Returns a variety of information about one or more users specified by the requested usernames (handles).
  - [getFollowing(\_:​userFields:​tweetFields:​paginationToken:​maxResults:​)](./getFollowing\(__userFields_tweetFields_paginationToken_maxResults_\)):
    Equivalent to `GET /2/users/:id/following`.
    Returns a list of users the specified user ID is following
  - [getFollowers(\_:​userFields:​tweetFields:​paginationToken:​maxResults:​)](./getFollowers\(__userFields_tweetFields_paginationToken_maxResults_\)):
    Equivalent to `GET /2/users/:id/followers`.
    Returns a list of users who are followers of the specified user ID
  - [requestUserCredentials(presentationContextProvider:​callbackURL:​with:​)](./requestUserCredentials\(presentationContextProvider_callbackURL_with_\)):
    Request user credentials by presenting Twitter's web-based authentication flow

# Global Variables

  - [userCredentials](./userCredentials)
  - [bearerToken](./bearerToken)

# Extensions

  - [Twift](./Twift)
  - [URLRequest](./URLRequest)
