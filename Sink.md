## app/channels/notification_channel.rb

```ruby
class NotificationChannel < ApplicationCable::Channel
  def subscribed
    stream_for 'me'
  end

  def unsubscribed
    # Any cleanup needed when channel is unsubscribed
  end
end
```

## app/controllers/notifications_controller.rb

```ruby
class NotificationsController < ApplicationController
  skip_before_action :verify_authenticity_token

  def create
    NotificationChannel.broadcast_to 'me', notification_params
  end

  private

  def notification_params
    params.require(:notification).permit(:name, :content)
  end
end
```
