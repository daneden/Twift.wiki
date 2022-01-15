# Types

  - [Twift](./Twift)
  - [TwiftError](./TwiftError):
    The error types relating to Twift instances and methods.
  - [Tweet.ReplyAudience](./Tweet_ReplyAudience)
  - [Tweet.ReferencedTweet.ReferenceType](./Tweet_ReferencedTweet_ReferenceType)
  - [Tweet.Fields](./Tweet_Fields)
  - [Tweet.Expansions](./Tweet_Expansions)
  - [User.Withheld.Scope](./User_Withheld_Scope)
  - [User.Fields](./User_Fields)
  - [User.Expansions](./User_Expansions)
  - [TwitterAPIData](./TwitterAPIData):
    The response object from the Twitter API containing the requested object(s) in the `data` property
  - [TwitterAPIDataAndIncludes](./TwitterAPIDataAndIncludes):
    A response object from the Twitter API containing the requested object(s) in the `data` property, and expansions in the `includes` property
  - [TwitterAPIDataIncludesAndMeta](./TwitterAPIDataIncludesAndMeta):
    A response object from the Twitter API containing the requested object(s) in the `data` property,  expansions in the `includes` property, and additional information (such as pagination tokens) in the `meta` property
  - [Meta](./Meta):
    An object containing pagination information for paginated requests
  - [BlockResponse](./BlockResponse):
    A response object containing information relating to a block status.
  - [TwitterAPIError](./TwitterAPIError):
    An error returned from the Twitter API
  - [FollowResponse](./FollowResponse):
    A response object containing information relating to a follow status.
  - [MuteResponse](./MuteResponse):
    A response object containing information relating to a mute status.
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
  - [OAuthCredentials](./OAuthCredentials)
  - [TagEntity](./TagEntity)
  - [User](./User)
  - [User.Includes](./User_Includes)
  - [User.UserProfileMetrics](./User_UserProfileMetrics)
  - [User.Withheld](./User_Withheld)
  - [User.Entities](./User_Entities)
  - [User.DescriptionEntity](./User_DescriptionEntity)
  - [User.MentionEntity](./User_MentionEntity)
  - [User.URLEntity](./User_URLEntity)
  - [User.URLEntityDetails](./User_URLEntityDetails)

# Global Typealiases

  - [RequestAuthenticationCompletion](./RequestAuthenticationCompletion)

# Global Functions

  - [requestUserCredentials(presentationContextProvider:​callbackURL:​with:​)](./requestUserCredentials\(presentationContextProvider_callbackURL_with_\)):
    Request user credentials by presenting Twitter's web-based authentication flow
  - [getBlockedUsers(for:​userFields:​tweetFields:​paginationToken:​maxResults:​)](./getBlockedUsers\(for_userFields_tweetFields_paginationToken_maxResults_\)):
    Returns a list of users who are blocked by the specified user ID.
  - [blockUser(sourceUserId:​targetUserId:​)](./blockUser\(sourceUserId_targetUserId_\)):
    Causes the source user to block the target user. The source user ID must match the currently authenticated user ID.
  - [unblockUser(sourceUserId:​targetUserId:​)](./unblockUser\(sourceUserId_targetUserId_\)):
    Causes the source user to block the target user. The source user ID must match the currently authenticated user ID.
  - [getFollowing(\_:​userFields:​tweetFields:​paginationToken:​maxResults:​)](./getFollowing\(__userFields_tweetFields_paginationToken_maxResults_\)):
    Returns a list of users the specified user ID is following.
  - [getFollowers(\_:​userFields:​tweetFields:​paginationToken:​maxResults:​)](./getFollowers\(__userFields_tweetFields_paginationToken_maxResults_\)):
    Returns a list of users who are followers of the specified user ID.
  - [followUser(sourceUserId:​targetUserId:​)](./followUser\(sourceUserId_targetUserId_\)):
    Allows a user ID to follow another user.
  - [unfollowUser(sourceUserId:​targetUserId:​)](./unfollowUser\(sourceUserId_targetUserId_\))
  - [getMutedUsers(for:​userFields:​tweetFields:​paginationToken:​maxResults:​)](./getMutedUsers\(for_userFields_tweetFields_paginationToken_maxResults_\)):
    Returns a list of users who are muted by the specified user ID.
  - [muteUser(sourceUserId:​targetUserId:​)](./muteUser\(sourceUserId_targetUserId_\)):
    Causes the source user to block the target user. The source user ID must match the currently authenticated user ID.
  - [unmuteUser(sourceUserId:​targetUserId:​)](./unmuteUser\(sourceUserId_targetUserId_\)):
    Causes the source user to block the target user. The source user ID must match the currently authenticated user ID.
  - [getUser(\_:​userFields:​tweetFields:​)](./getUser\(__userFields_tweetFields_\)):
    Returns a variety of information about a single user specified by the requested ID.
  - [getUserBy(username:​userFields:​tweetFields:​)](./getUserBy\(username_userFields_tweetFields_\)):
    Returns a variety of information about a single user specified by the requested username.
  - [getMe(userFields:​tweetFields:​)](./getMe\(userFields_tweetFields_\)):
    Returns a variety of information about the currently-authenticated user
  - [getUsers(\_:​userFields:​tweetFields:​)](./getUsers\(__userFields_tweetFields_\)):
    Returns a variety of information about one or more users specified by the requested IDs.
  - [getUsersBy(usernames:​userFields:​tweetFields:​)](./getUsersBy\(usernames_userFields_tweetFields_\)):
    Returns a variety of information about one or more users specified by the requested usernames (handles).
