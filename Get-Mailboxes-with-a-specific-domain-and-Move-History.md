

Get-Mailbox -ResultSize unlimited | ?{$_.PrimarySMTPAddress -like ""} | Get-MailboxStatistics -IncludeMoveHistory | select DisplayName,MoveHistory