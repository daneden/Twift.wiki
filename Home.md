# Types

  - [Twift](./Twift)
  - [TwiftError](./TwiftError):
    The error types relating to Twift instances and methods.
  - [MediaType](./MediaType)
  - [Poll.VotingStatus](./Poll_VotingStatus)
  - [Tweet.ReplyAudience](./Tweet_ReplyAudience):
    The audience that can reply to an associated Tweet
  - [Tweet.ReferencedTweet.ReferenceType](./Tweet_ReferencedTweet_ReferenceType):
    The type of reference for referenced Tweets
  - [Tweet.Fields](./Tweet_Fields):
    Optional fields that can be requested for Tweet objects
  - [Tweet.Expansions](./Tweet_Expansions):
    Available fields that can be expanded on Tweet objects
  - [WithheldInformation.Scope](./WithheldInformation_Scope):
    Scopes for withheld information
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
  - [TwitterAPIManyErrors](./TwitterAPIManyErrors):
    An array of errors returned from the Twitter API
  - [FollowResponse](./FollowResponse):
    A response object containing information relating to a follow status.
  - [Media](./Media)
  - [Media.Metrics](./Media_Metrics)
  - [Media.PublicMetrics](./Media_PublicMetrics)
  - [MuteResponse](./MuteResponse):
    A response object containing information relating to a mute status.
  - [Place](./Place)
  - [GeoJSON](./GeoJSON)
  - [Geo](./Geo):
    An object containing details for a location
  - [Geo.Coordinates](./Geo_Coordinates)
  - [Poll](./Poll)
  - [Poll.Option](./Poll_Option)
  - [Tweet](./Tweet)
  - [Tweet.Attachments](./Tweet_Attachments)
  - [Tweet.Entities](./Tweet_Entities)
  - [Tweet.AnnotationEntity](./Tweet_AnnotationEntity)
  - [Tweet.URLEntity](./Tweet_URLEntity)
  - [Tweet.NonPublicMetrics](./Tweet_NonPublicMetrics):
    Tweet engagement metrics only visible to the Tweet author/promoter
  - [Tweet.OrganicMetrics](./Tweet_OrganicMetrics):
    Tweet engagement metrics only visible to the Tweet author/promoter
  - [Tweet.PromotedMetrics](./Tweet_PromotedMetrics):
    Tweet engagement metrics only visible to the Tweet author/promoter
  - [Tweet.PublicMetrics](./Tweet_PublicMetrics):
    Tweet engagement metrics that are visible to everyone on Twitter
  - [Tweet.ReferencedTweet](./Tweet_ReferencedTweet)
  - [Tweet.Includes](./Tweet_Includes)
  - [OAuthCredentials](./OAuthCredentials)
  - [TagEntity](./TagEntity)
  - [MentionEntity](./MentionEntity)
  - [WithheldInformation](./WithheldInformation):
    Information about reasons why and/or countries where the associated content is withheld
    More information: https://help.twitter.com/en/rules-and-policies/tweet-withheld-by-country
  - [User](./User)
  - [User.Includes](./User_Includes)
  - [User.UserProfileMetrics](./User_UserProfileMetrics)
  - [User.Entities](./User_Entities)
  - [User.DescriptionEntity](./User_DescriptionEntity)
  - [User.URLEntity](./User_URLEntity)
  - [User.URLEntityDetails](./User_URLEntityDetails)

# Global Typealiases

  - [RequestAuthenticationCompletion](./RequestAuthenticationCompletion)

# Global Functions

  - [requestUserCredentials(presentationContextProvider:​callbackURL:​with:​)](./requestUserCredentials\(presentationContextProvider_callbackURL_with_\)):
    Request user credentials by presenting Twitter's web-based authentication flow
  - [getBlockedUsers(for:​userFields:​expansions:​tweetFields:​paginationToken:​maxResults:​)](./getBlockedUsers\(for_userFields_expansions_tweetFields_paginationToken_maxResults_\)):
    Returns a list of users who are blocked by the specified user ID.
  - [blockUser(sourceUserId:​targetUserId:​)](./blockUser\(sourceUserId_targetUserId_\)):
    Causes the source user to block the target user. The source user ID must match the currently authenticated user ID.
  - [unblockUser(sourceUserId:​targetUserId:​)](./unblockUser\(sourceUserId_targetUserId_\)):
    Causes the source user to block the target user. The source user ID must match the currently authenticated user ID.
  - [getFollowing(\_:​userFields:​expansions:​tweetFields:​paginationToken:​maxResults:​)](./getFollowing\(__userFields_expansions_tweetFields_paginationToken_maxResults_\)):
    Returns a list of users the specified user ID is following.
  - [getFollowers(\_:​userFields:​tweetFields:​paginationToken:​maxResults:​)](./getFollowers\(__userFields_tweetFields_paginationToken_maxResults_\)):
    Returns a list of users who are followers of the specified user ID.
  - [followUser(sourceUserId:​targetUserId:​)](./followUser\(sourceUserId_targetUserId_\)):
    Allows a user ID to follow another user.
  - [unfollowUser(sourceUserId:​targetUserId:​)](./unfollowUser\(sourceUserId_targetUserId_\))
  - [getMutedUsers(for:​userFields:​expansions:​tweetFields:​paginationToken:​maxResults:​)](./getMutedUsers\(for_userFields_expansions_tweetFields_paginationToken_maxResults_\)):
    Returns a list of users who are muted by the specified user ID.
  - [muteUser(sourceUserId:​targetUserId:​)](./muteUser\(sourceUserId_targetUserId_\)):
    Causes the source user to block the target user. The source user ID must match the currently authenticated user ID.
  - [unmuteUser(sourceUserId:​targetUserId:​)](./unmuteUser\(sourceUserId_targetUserId_\)):
    Causes the source user to block the target user. The source user ID must match the currently authenticated user ID.
  - [getTweet(\_:​tweetFields:​expansions:​userFields:​)](./getTweet\(__tweetFields_expansions_userFields_\))
  - [getTweets(\_:​tweetFields:​expansions:​userFields:​)](./getTweets\(__tweetFields_expansions_userFields_\))
  - [getUser(\_:​userFields:​expansions:​tweetFields:​)](./getUser\(__userFields_expansions_tweetFields_\)):
    Returns a variety of information about a single user specified by the requested ID.
  - [getUserBy(username:​userFields:​expansions:​tweetFields:​)](./getUserBy\(username_userFields_expansions_tweetFields_\)):
    Returns a variety of information about a single user specified by the requested username.
  - [getMe(userFields:​expansions:​tweetFields:​)](./getMe\(userFields_expansions_tweetFields_\)):
    Returns a variety of information about the currently-authenticated user
  - [getUsers(\_:​userFields:​expansions:​tweetFields:​)](./getUsers\(__userFields_expansions_tweetFields_\)):
    Returns a variety of information about one or more users specified by the requested IDs.
  - [getUsersBy(usernames:​userFields:​expansions:​tweetFields:​)](./getUsersBy\(usernames_userFields_expansions_tweetFields_\)):
    Returns a variety of information about one or more users specified by the requested usernames (handles).
