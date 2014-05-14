Any non-discrete animation that is to be abruptly cut off—for the purpose of a repeat or not—will throw an error. This can typically be caused by the use of `repeatDur`,`end` and/or syncbases.

Technically, this is not impossible, but I have no use for this and haven't the time the calculate the interpolations necessary to  make it happen. Feel free to submit a PR.